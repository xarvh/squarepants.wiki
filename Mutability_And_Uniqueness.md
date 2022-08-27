
This is a *specification* of Squarepants Mutability/Uniqueness system.
It is meant to be complete and accurate, it is **NOT** meant as newbie-friendly introduction.

Squarepants implements [uniqueness typing](http://edsko.net/2017/01/08/linearity-in-haskell/) and uses it to manage in-place mutation, track variables lifetime and manage side effects.

Uniqueness typing allows Squarepants to ensure that, at any given time, there is only a single reference to a particular item.

All the crunching is done at compile time, which means that, for unique values, the run-time does not need to keep track of allocation/destruction: no garbage collection, no reference counting needed.



How does it look like?
======================


### Example: stateful loop

    ```
    average as [Number]: Number =
        numbers:

        # The core function `mut` transforms an immutable value in a unique one
        # Unique values can be changed in place, ie, "mutated"
        @total as @Number =
            mut 0

        @count as @Number =
            mut 0

        List.each numbers number:
            @total += number
            @count += 1

        # Most algebraic operators accept both immutable and unique values
        # Also in Squarepants division by 0 yields 0
        @total / @count
    ```


### Example: File IO

    ```
    logToFile as @IO: Text: Result IO.Error None =
        @io: content:

        IO.openFile @io IO.Append "blah.log"
        >> isOk @fileDescriptor:

        IO.writeFile @io content @fileDescriptor

        # fileDescriptor is automatically closed here
    ```


Rationale
=========

* Faster number-crunching

* Opt-in manual control of memory allocation

* Some algorithms are easier to express with mutability

* Rust-like lifetime check of resources

* Can replace several monads (State, IO, Random...)
  - Monads are trickier to understand for newcomers
  - Monads cannot be easily composed
  - Changing a piece of code to use monads often requires re-arranging a lot of code.



Design requirements and considerations
======================================

* Forbid global uniques

* Prevent losing references to uniques: we should always know exactly when to deallocate them

* Mutation should visibly stand out in the code

* All things being equal, a system that it is easy to understand is better than a system that is powerful



Specification
=============


Terminology
-----------

Values in Squarepants can be either "unique" or "immutable".

Unique values must be referenced by exactly one variable at the time, but they can be mutated.

Immutable value can be safely duplicated across variables and expressions, but are constant and cannot be mutated.



Uniqueness typing
-----------------


* Types can be flagged as "unique"

    ```
    @Int

    @aTypeVariable

    @(Text: Int)
    ```


* Unique types are not interchangeable with their immutable counterpart: using
  an unique in place of an immutable will result in a type error.

  However, most algebraic operators (+, -, /, \*, ...) will accept both uniques and immutables.


* A variable with unique type must be explicitly declared as unique with `@`.

    ```
    @x as @Int =
        mut 1
    ```

  Where `mut as a: @a` is a core function.


* Referencing a unique variable "transfers" its value out of the variable; the variable cannot be used any more and referencing it again in the code will cause a compiler error:

    ```
    @x =
        mut 1

    @y =
        # The first time we do it it works!
        x

    @z =
        # But here `x` is now tranferred, so we get a compiler error!
        x
    ```

  Likewise
    ```
    @x =
        mut 1

    @y =
        x & x
    ```
  Will produce an error.

  This is where the "uniqueness" comes from: unique values can be passed around, but not duplicated.


* Functions can consume mutables by using `:-` instead of `:`
    ```
    consumer as @Int:- None =
        x:-
        x
        None

    @x =
        mut 1

    consumer x
    ```

  When consumed the `@` is optional in annotation, definition and call, and will be removed by the formatter.


* "When we construct a function with mutable elements in its closure that function itself must be mutable."

    ```
    @x =
        mut 1

    # `f` must be mutable
    # `x` is consumed even if `f` is never called
    @f as @(Int: Int) =
        y: x + 1
    ```

    Just like any other mutable value, referencing a mutable function, including calling it, will consume it.


Mutation
--------


* Mutables can be mutated in place

    ```
    @x =
        mut 1

    @x += 2

    # `x` now contains 3
    ```

  Mutation does NOT consume the mutable, but requires the mutable not to be consumed.


To keep things sane and consistent, the behaviour of mutation is formalized as a "reassignment" of a consumed variable:

    ```
    returnValue =
        mutate @unique
    ```

  must be equivalent to

    ```
    returnValue & unique =
        mutate unique
    ```

**Explicit reassignment is intentionally left out of the language,** but it is the best way to describe mutability and solve issues about its behavior.


Something comparable to re-assignment can be achieved with the `reassign` core functions:
    * `reassign as @a: (a:- @a): b with b CanBeMutable`
    * `reassign2 as @a: @b: (a:- b:- @a & @b): c with c CanBeMutable`
    * ...


---> ASIDE <---
Given `fun as A: @B: C: @D: E: F` at which point of the lambda chain are the uniques re-assigned?

While auto-curry is still in the language, the point is determined according to these rules:
  * On a call: assume that the function is called correctly and totally
  * On a definition: read explicit lambdas (skipping let..ins) until there isn't any more
  * On a type def: read until there is a lambda whose output type is not a lambda

These are both confusing and limiting, but will change once auto-currying is removed, becoming "whenever the function ends".
A `;` can be used in a call of a function that returns another function.


* A function can be defined to mutate its arguments.

    ```
    funz as @A: None =
        @a:

        mutateAnA @a

        None
    ```

  In both the type annotation and the implementation parameter, `@` flags the argument as mutating.
  `@` is also used for the mutable call.


* Calling a function that mutates a unique variable temporarily consumes the variable.

    ```
    funz2 @a @a
    ```

  is invalid, because the second reference to `a` happens while the first reference has already consumed it.

---> ASIDE <---
Once auto-currying is eliminated, we can use `;` to delimit where a call to a function end and the call to the returned function starts:
For example, assuming `funz2 as @a, @a: @a: a`
    ```
    funz2 @a @b; @b
    ```
  is valid, because the second reference to `b` happens after the first `b` has been re-assigned.


* Functions that mutate their arguments cannot be auto-curried; partial calls will result in a compiler error.



Mutating a variable in the parent scope
---------------------------------------


    ```
    blah =
        @m:
        item:

        @m += 1
        item + 1

    # This is not valid, `blah` cannot be partially called
    List.map (blah @mu) list
    ```


    ```
    res =
        list >> List.map item:
              @m += 1
              item + 2

        |
        |
        v

    res & m =
        list >> List.map m item: m:
              item + 2 & m + 1
    ```


    "`meh` requires `m` to be in scope"
    ```
    @m =
        ...

    meh =
        item:
            @m += 1
            item + 2

    meh
    ```



---> ISSUE? <---
aFunction (returnsALambda @mutable) @mutable (returnsALambda @mutable)



TODO: reword "tainted" to "requires"


* A function that mutates any mutable belonging to an ancestor scope (ie, any mutable other than its own argument or those declared in its own closure) is "tainted" by that mutable
    ```
    @x =
        mut 1

    # f is tainted by x
    f =
        n:
        @x += a
    ```

* Any expression that includes a tainted value is itself tainted

* Values containing tainted function cannot be returned
  Because mutables need to be "returned and re-assigned" this also means that tainted expressions cannot be used to mutate variables that contain functions.
    ```
    addFunctions as @Array (Int: Int): None =
        @functions:

        @x =
            mut 1

        f as Int: Int =
            n:
            @x += a
            n

        # This will cause a compiler error!
        Array.push f @functions

        None
    ```

* Tainted expressions cannot be evaluated at a point where the mutable that taints them has been consumed
    ```
    @x =
        mut 1

    # f is tainted by x
    f =
        n:
        @x += a

    @y =
        x

    # This will cause a compiler error, because `x` is consumed
    f 0
    ```


Records
-------

* A record that has at least one mutable attribute is itself mutable
    ```
    # r is mutable
    @r as { x as Int, y as @Int } =
        { x = 0, y = mut 0 }
    ```

* An immutable attribute of a mutable record can be unpacked to an immutable
    ```
    @r = { x = 0, y = mut 1 }

    { x = immutableX, y = @mutableY } =
        r

    # r is consumed
    # `immutableX` has type `Number`
    # `mutableY` has type `@Number`
    ```

    Alternatively:
    ```
    @r = { x = 0, y = mut 1 }

    { x, @y } =
        r

    # r is consumed
    # `x` has type `Number`
    # `y` has type `@Number`
    ```


* The attribute of a mutable record can be accessed as a mutable:
    ```
    @record.x += 3
    ```

  This must behaves exactly as:
    ```
    { @x, ... } = record
    @x += 3
    record = { x, ... }
    ```

  This means that while @record.x is being used, `record` is temporarily consumed.
    ```
    doStuff @record.x @record.y
    ```
  will produce an error, because `record` is temporarily consumed by the first argument.

  ---> FUTURE <---
  We can allow for the same call to unpack more than one attribute, but for now we can get away without that.


  Immutables can be unpacked the same way, which means that
    ```
    a = record.y
    ```
  does not consume `record` as long as `y` is immutable.


  NOTE:
  The Canonical AST can represent this with a (RecordAccess IsMutable) constructor.
  Then I can get rid of the attrPath.
  Also, it makes `().attribute` possible.



---> minor issue <---
An important use for records is as named arguments for function parameters.

With the system currently specced, this is cluncky and does not work well with mutation.

    ```
    alias SomeFunctionPars = {
        , aMutablePar as @Int
        , anImmutablePar as Int
        }

    someFunction as @SomeFunctionPars: None =
        @{ aMutablePar, anImmutablePar }:


    scope =
        @aMutablePar =
            mut thing

        someOtherThing =
            ...

        # THIS IS NOT (yet?) VALID SYNTAX
        someFunction {
            , @aMutablePar
            , anImmutablePar
            }
    ```

Something like this would be a very nice to have, but right now I can't think of any clean way to do it.



Unions
------

* Constructors that take at least one mutable argument will produce a mutable version of their type
    ```
    union Something =
        , Mutable @Int
        , Immutable Int

    @m as @Something =
        Mutable (mut 0)

    i as Something =
        Immutable 1
    ```


* Union type tyvar arguments always have the CanBeMutable flag (see below)
    ```
    union Result error payload =
        , Err error
        , Ok payload

    @ok as Result error @Int =
        Ok (mut 0)

    @err as Result Text @payload =
        Err ""
    ```


* Mutable unions can be unpacked to immutable constructor arguments
    ```
    union Blah a =
        , X @Int
        , Y Int
        , Z Int a


    meh as Blah @Int:- Text =
        blah:-

        try blah as

            X @m:
                "m is mutable"

            Y i:
                "i is immutable"

            Z i m:
                "m is mutable, i is not"
    ```


Function polymorphism
---------------------

---> This is probably something I can implement afterwards if I actually need it <---

    ```
    map as (a:- b): Maybe a:- Maybe b with a, b CanBeMutable =
        ...
    ```

---> ISSUE <---
In the given example, `a` and `b` cannot be independently mutable.
They must be either both mutable, either both immutable.
If I understand correctly, Clean expresses this as something like `a <= b` which is both mathematically beautiful and confusing.
I could probably use something like `with (a, b) CanBeMutable`?
It also depends how much of a pain is it to implement it.

For the time being I might also be able to get away without this polymorphism.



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

