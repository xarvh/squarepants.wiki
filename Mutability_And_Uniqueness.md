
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

        # The core function `uni` transforms an immutable value in a unique one
        # Unique values can be changed in place, ie, "mutated"
        @total as @Number =
            uni 0

        @count as @Number =
            uni 0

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
    !Int

    !aTypeVariable

    !(Text: Int)
    ```


* Unique types are not interchangeable with their immutable counterpart: using
  an unique in place of an immutable will result in a type error.

  However, most algebraic operators (+, -, /, \*, ...) will accept both uniques and immutables.


* A variable with unique type must be explicitly declared as unique with `!`.

    ```
    !x as !Int =
        uni 1
    ```

  Where `uni as a: !a` is a core function.


* Referencing a unique variable *spends* it, which means that referencing the variable again will cause a compiler error.

    ```
    !x =
        uni 1

    !y =
        # The first time we do it it works!
        x

    !z =
        # But here `x` is now tranferred, so we get a compiler error!
        x
    ```

  Likewise
    ```
    !x =
        uni 1

    !y =
        x & x
    ```
  Will produce an error.

  This is where the "uniqueness" comes from: unique values can be passed around, but not duplicated.


* "When we construct a function with unique elements in its closure that function itself must be mutable."

    ```
    !x =
        uni 1

    # `f` must be mutable
    # `x` is spent even if `f` is never called
    !f as !(Int: Int) =
        y: x + 1
    ```

    Just like any other mutable value, referencing a mutable function, including calling it, will spend it.


Reassignment and Recycling
--------------------------


* A spent variable can be reassigned:

    ```
    !x =
        uni 0

    someFunction x

    x @=
        uni 0
    ```

  Reassigning a non-spent variable will cause a compiler error.


* Certain functions *recycle* uniques instead of spending them:

    ```
    !x =
        uni 1

    incrementByOne @x

    # `x` now contains 2 and can be used again
    ```

  Recycling should be thought of as an implicit re-assignment, which means that
  *as far as uniqueness checking is concerned*
    ```
    incrementByOne @x
    ```
  is equivalent to
    ```
    x = incrementByOne x
    ```

  ASIDE:
  This recycling feature is why the language is dropping auto-currying:
  for a function with more than one argument we need to be able to determine *when*
  the reassignment takes place.
  With non-automatically curried functions, we have an obvious place where to do this.

  While auto-curry is still in the language, the re-assignment point is determined according to these rules:
    * On a call: assume that the function is called correctly and totally
    * On a definition: read explicit lambdas (skipping let..ins) until there isn't any more
    * On a type def: read until there is a lambda whose output type is not a lambda
    -> Functions that mutate their arguments cannot be auto-curried; partial calls will result in a compiler error.


* Recycling functions are defined by replacing the `!` in the argument with an `@`, and must guarantee
  that at the end of their execution the recycled unique is non-spent.

    ```
    aFunction as @Int: None =
        @a:

        a @= a + 1

        None
    ```

  In both the type annotation and the implementation parameter, `@` flags the argument as mutating.


* Calling a function that recycles a unique variable temporarily spends the variable.

    ```
    funz @a @a
    ```

  is invalid, because the second reference to `a` happens while the first reference has already spent it.

  (Remember that the uniqueness checker considers `funz @a @a` equivalent to `a = funz a a`, which is invalid).



Recycling a variable in the parent scope
----------------------------------------

* Functions can recycle a variable from the parent scope.
  The uniqueness check behaves as if the function took an extra, implicit parameter.

    ```
    result =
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

  This means that the function can be used only in the scope where the unique is declared,
  because otherwise it would not be possible to pass it.


* We say that a function that recycles any unique belonging to an ancestor scope (ie, any unique other than its own argument or those declared in its own closure) is *requires* that unique.
    ```
    !x =
        uni 1

    # f requires x
    f =
        n:
        @x += a
    ```

* A expression requires all the requirements of its sub-expressions.

* Expressions with any such requirement cannot be returned.

  --> A function call that recycles a unique also adds all its requirements to the unique.
  This is a result of the correspondence between recycling and "return and reassign":
    ```
    doStuff variableWithRequirements @x
    ```
  should be thought as
    ```
    x = doStuff variableWithRequirements x
    ```
  which means that the reassigned value of x inherits all the requirements of `variableWithRequirements`.

  --> Functions cannot add requirements to the arguments they recycle
  Again, this is a consequence of the "return and reassign" equivalence:

    ```
    addFunctions as @Array (Int: Int): None =
        @functions:

        @x =
            uni 1

        f as Int: Int =
            n:
            @x += a
            n

        Array.push f @functions
    ```

  `f` requires `x`.

  `Array.push f @functions` uses `f`, and therefore it too requires `x`.

  `Array.push f @functions` should be thought as `functions = Array.push f functions`, which means that
  the reassigned `functions` value also requires `x`.

  `addFunctions` must return `functions`, but since the latter has requirements, `addFunctions` is invalid.


* Expressions with requirements cannot be evaluated at a point where the unique they require has been consumed
    ```
    !x =
        uni 1

    # f requires x
    f =
        n:
        @x += a

    !y =
        x

    # This will cause a compiler error, because `x` is consumed
    f 0
    ```


Records
-------

* A record that has at least one unique attribute is itself unique
    ```
    # r is unique because y is unique
    !r as { x as Int, y as !Int } =
        { x = 0, y = uni 0 }
    ```

* An immutable attribute of a mutable record can be unpacked to an immutable
    ```
    !r = { x = 0, y = uni 1 }

    { x = immutableX, y = !mutableY } =
        r

    # r is consumed
    # `immutableX` has type `Number`
    # `mutableY` has type `!Number`
    ```

    Alternatively:
    ```
    !r = { x = 0, y = uni 1 }

    { x, !y } =
        r

    # r is consumed
    # `x` has type `Number`
    # `y` has type `!Number`
    ```


* The attribute of an unique record can be recycled directly:
    ```
    @record.x += 3
    ```

  This behaves exactly as:
    ```
    { !x, ... } = record
    @x += 3
    record = { x, ... }
    ```

  This means that while record.x is being used, `record` is temporarily consumed.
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
  The Canonical AST can represent this with a (RecordAccess IsUnique) constructor.
  Then I can get rid of the attrPath for everything but recycled arguments?
  Also, it makes `().attribute` possible.



---> NON-BLOCKING ISSUE <---
An important use for records is as named arguments for function parameters.

With the system currently specced, this is cluncky and does not work well with recycling.

    ```
    alias SomeFunctionPars = {
        , aMutablePar as !Int
        , anImmutablePar as Int
        }

    someFunction as @SomeFunctionPars: None =
        @{ aMutablePar, anImmutablePar }:


    scope =
        !aMutablePar =
            uni thing

        someOtherThing =
            ...

        # THIS IS NOT (yet?) VALID SYNTAX
        someFunction {
            , @aMutablePar
            , anImmutablePar
            }
    ```

Something like this would be a very nice to have, but right now I can't think of any clean way to do it.


    !anUnique = ...
    anImmutable = ...


    someFunction { @anUnique, anImmutable }

    --->

    { anUnique } @= someFunction { anUnique, anImmutable }
  


















Unions
------

* Constructors that take at least one mutable argument will produce a mutable version of their type
    ```
    union Something =
        , Mutable @Int
        , Immutable Int

    @m as @Something =
        Mutable (uni 0)

    i as Something =
        Immutable 1
    ```


* Union type tyvar arguments always have the CanBeMutable flag (see below)
    ```
    union Result error payload =
        , Err error
        , Ok payload

    @ok as Result error @Int =
        Ok (uni 0)

    @err as Result Text @payload =
        Err ""
    ```


* Mutable unions can be unpacked to immutable constructor arguments
    ```
    union Blah a =
        , X @Int
        , Y Int
        , Z Int a


    meh as Blah !Int: Text =
        !blah:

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
    map as (a: b): Maybe a: Maybe b with a, b CanBeUnique =
        ...
    ```

---> ISSUE <---
In the given example, `a` and `b` cannot be independently mutable.
They must be either both mutable, either both immutable.
If I understand correctly, Clean expresses this as something like `a <= b` which is both mathematically beautiful and confusing.
I could probably use something like `with (a, b) CanBeMutable`?
It also depends how much of a pain it is to implement it.

For the time being I might also be able to get away without this polymorphism.



Test cases
==========


PREVENT: loss of reference
--------------------------

`increment` can be executed arbitrarily, there is no way to decide when `counter` should be deallocated.

    ```
    variantA =
        @counter =
            uni 0

        increment =
            None:
            @counter += 1

        increment


    variantB =
        @anArrayOfFunctions:

            @counter =
                uni 0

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
            uni 0

        List.each list item:
            count
    ```

Solution: `item: count` is itself unique, cannot be passed to `List.each`.


PREVENT: mutable duplication
----------------------------

If `funz` can be called by passing the same unique twice, then its uniqueness is broken.

    ```
    @x =
        uni 0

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
            uni 0

        List.each list item:
            @count += 1

    variantB =
        @mutable: x:
            @mutable += 1

