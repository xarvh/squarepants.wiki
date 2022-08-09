
Squarepants implements [uniqueness typing](http://edsko.net/2017/01/08/linearity-in-haskell/) and uses it to manage in-place mutation, track variables lifetime and manage side effects.

Uniqueness typing allows Squarepants to ensure that, at any given time, there is only a single reference to a particular item.

All the crunching is done at compile time, which means that, for unique values, the run-time does not need to keep track of allocation/destruction: no garbage collection, no reference counting needed.



---> ASIDE <---
In the following notes, you will see a `;` being used.
This is not the final version of the syntax.
(And I don't even know how it interacts with `>>`)

In fact, for the time being, it's faster to implement the system with no need to specify `;`:
  * On a call: assume that the function is called correctly and totally
  * On a definition: read explicit lambdas (skipping let..ins) until there isn't any more
  * On a type def: read until there is a lambda whose output type is not a lambda

However, this comes with a lot of baggage and I might end up with actually needing `;`.
I haven't decided yet, and probably won't be able to decide until I actually use the system.
I might even ditch auto-currying entirely in favor of going back to SP's original lambda syntax,
maybe with arbitrary partial application.

    f = fn x y z: ...

    g = f 1 _ 5



How does it look like?
======================


### Example: managing state

    ```
    average as [Number]: Number =
        numbers:

        # The core function `mut` transforms an immutable value in a mutable one
        @total as @Number =
            mut 0

        @count as @Int =
            mut 0

        List.each numbers number:
            @total += number
            @count += 1

        # Most algebraic operators accept both immutable and mutable values
        # Also in Squarepants division by 0 yields 0
        @total / @count
    ```


### Example: File IO

    ```
    logToFile as @IO: Text:; Result IO.Error None =
        @io: content:;

        IO.openFile @io IO.Append "blah.log";
        >> isOk @fileDescriptor:

        IO.writeFile @io content @fileDescriptor;

        # fileDescriptor is automatically closed here
    ```



Rationale
=========

* Faster number-crunching

* Opt-in manual control of memory allocation

* Some algorithms are easier to express with mutability

* Rust-like lifetime check of resources

* Uniqueness typing can be used in place of different monads (State, IO, Random...)
  - It is easier to understand for newcomers
  - It does not require a dedicated syntax, which means it's easier to insert it post-hoc in larger pieces of code without having to rewrite everything.
  - However, it is less flexible than monads



Design requirements and considerations
======================================

* Forbid global mutables

* Prevent losing references to mutables: we should always know exactly when to deallocate them

* Mutations and mutable variables should visibly stand out in the code

* All things being equal, a system that it is easy to understand is better than a system that is powerful



Specification
=============


Uniqueness typing
-----------------


* Types can be flagged as "unique"

    ```
    1,Int

    1,{ x as Int, y as Int }

    { x as Int, y as 1,Int }

    1,Maybe Int

    1,(Text: Int)
    ```


* Unique types are not interchangeable with their non-unique counterpart: using
  a unique in place of a non-unique will result in a type error.
  However, most algebraic operators will accept both uniques and non-uniques.


* A variable whose type contains at least a (non function argument) unique, is treated as unique
  and must be explicitly declared as unique with `@`.

    ```
    @x as Maybe 1,Int =
        Just (mut 1)
    ```

  Where `mut as a: 1,a` is a core function.


* Referencing a unique variable in any way "consumes" it


* Referencing a consumed variable causes a compiler error

    ```
    @x =
        mut 1

    y =
        x + 1

    z =
        x + 2 # Compiler error!
    ```


* "When we construct a function with unique elements in its closure that function itself must be unique."

    ```
    @x =
        mut 1

    # `f` must be unique
    # `x` is consumed even if `f` is never called
    @f as 1,(Int: Int) =
        y: x + 1
    ```



Mutation
--------

To keep things sane and consistent, the behaviour of mutation is formalized as a reassignment:

    returnValue =
        mutate @unique

Must be equivalent to

    returnValue & unique =
        mutate unique

Explicit reassignment is not something that I want to support, but it is the best way to describe mutability and solve issues about its behavior.

The `;` marks the point in the lambda chain where the uniques are "returned and reassigned".



* Uniques can be mutated in place

    ```
    @x =
        mut 1

    incrementBy 2 @x;

    # `x` now contains 3
    ```

  Because explicit reassignment is not available, we have these core functions:
    * `reassign as @a: (1,a: 1,a):; b with b CanBeMutable`
    * `reassign2 as @a: @b: (1,a: 1,b: 1,a & 1,b):; c with c CanBeMutable`
    * ...


* A function can be defined to mutate its arguments:

    ```
    funz as A: @B: C: @D:; E: F =
        a:

        @b:
            # `b` can be referenced from here on
        c:

        @d:;
            # `d` can be referenced from here on

            # Notice that `@d:;` ends with `;`
            # This means that after this block, `b` and `d` won't be available any more.

        e:
            # Mutating `b` or `d` here results in a compiler error.
    ```


* In both the type annotation and the implementation, `@` flags the argument as mutating.
  If the type is not unique already, it will be made wholly unique.


* Calling a function that mutates a unique variable temporarily consumes the variable.
  The `:;` flags the lambda after which the flagged uniques are re-assigned.
  The single `;` does the same for the function call.

  For example, assuming `funz2 as @a: @a:; @a:; a`

    ```
    funz2 @a @a; @b
    ```

  is invalid, because the second reference to `a` happens while the first reference has already consumed it.

  At the same time:

    ```
    funz @a @b; @b
    ```

  is valid, because the second `b` is referenced after the first has been re-assigned.


* Functions that mutate their arguments cannot be auto-curried; partial calls before the `;` will result in a compiler error.



Mutating a unique in the parent scope
-------------------------------------

* A lambda that mutates any unique belonging to an ancestor scope (ie, any unique other than its own argument or those declared in its own closure) is "tainted" by that unique

* Any expression that includes a tainted value is itself tainted

* Values containing tainted lambdas cannot be returned
  Because mutables need to be "returned and re-assigned" this also means that tainted expressions cannot be used to mutate uniques that contain lambdas.

* Tainted expressions cannot be evaluated at a point where the unique variable that taints them has been consumed


Records
-------

* Definition and unpacking:
    ```
    @record = {
        , x = aMutable
        , y = anImmutable
        }

    { x = @aMutable, y = anImmutable } =
        record
    ```


* The attribute of a mutable record can be accessed as a mutable:
    ```
    @record.x += 3
    ```

  Behaves exactly like:
    ```
    { @x, ... } = record
    @x += 3
    record = { x, ... }
    ```

  That would work also with an immutable, which means that
    ```
    a = record.y
    ```

  Does not consume `record` as long as `y` is immutable.


  NOTE:

  It works also for nested records:
    ```
    @record.nested.x += 1
    ```

  is shorthand for:
    ```
    { @nested, ... } = record
    { @x, ... } = nested
    @x += 3
    nested = { @x, ... }
    ```

  NOTE:

  CA can represent this with a (RecordAccess IsMutable) constructor
  Then I can get rid of the attrPath.
  Also, it makes `().attribute` possible.


  NOTE: Can we use mixed records for function named parameters?

    ```
    alias SomeFunctionPars = {
        , aMutablePar as 1,Int
        , anImmutablePar as Int
        }

    someFunction as @SomeFunctionPars:; None =
        @{ aMutablePar, anImmutablePar }:;
    ```

---> ISSUE <---
What is the syntax for unpacking mutables from a mutable record argument?
Should it be doable at all?




Unions
------

TODO




Function polymorphism
---------------------


Maybe.map ?





Test cases
==========


PREVENT: loss of reference
--------------------------

`increment` can be executed arbitrarily, there is no way to decide when `counter` should be deallocated.

    ```
    variantA =
        @counter =
            mut 0

        increment =
            None:
            @counter += 1

        increment


    variantB =
        @anArrayOfFunctions:

            @counter =
                mut 0

            increment as None: None =
                None:
                @counter += 1

            Array.push increment @anArrayOfFunctions
    ```

SolutionA: `increment` is tainted by `counter` and cannot be returned

SolutionB: `Array.push increment @anArrayOfFunctions` is tainted by `increment` and can't mutate `anArrayOfFunctions`



PREVENT: multiple consumes
--------------------------

    ```
    aFunction =
        consumeMe: somethingElse:
        ...

    aScope =
        @mutable = ...

        partiallyApplied =
            aFunction mutable

        partiallyApplied None
        partiallyApplied None
        partiallyApplied None
    ```


Solution: `partiallyApplied` is unique, cannot be called more than once.


PREVENT: multiple consumes 2
----------------------------

    ```
    d =
        @count =
            mut 0

        List.each list item:
            count
    ```

Solution: `item: count` is itself unique, cannot be passed to `List.each`.


PREVENT: mutable duplication
----------------------------

If `funz` can be called by passing the same unique twice, then its uniqueness is broken.

    ```
    @x =
        mut 0

    funz @x @x;
    ```

Solution: the first reference to `x` temporarily consumes it, making it unavailable for the second reference.


ALLOW: functions that consume not-at-the-end?
---------------------------------------------

    aFunction =
        unique: somethingElse:
            consumeTheMutable unique


ALLOW: mutate variable from ancestor scope
------------------------------------------

    variantA =
        @count =
            mut 0

        List.each list item:
            @count += 1

    variantB =
        @mutable: x:
            @mutable += 1

