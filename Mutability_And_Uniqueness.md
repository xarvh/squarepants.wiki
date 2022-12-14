
This is a *specification* of Squarepants Mutability/Uniqueness system.
It is meant to be complete and accurate, it is **NOT** meant as newbie-friendly introduction.

Squarepants implements [uniqueness typing](http://edsko.net/2017/01/08/linearity-in-haskell/) and uses it to manage in-place mutation, track variables lifetime and manage side effects.

Uniqueness typing allows Squarepants to ensure that, at any given time, there is only a single reference to a particular item.

All the crunching is done at compile time, which means that, for unique values, the run-time does not need to keep track of allocation/destruction: no garbage collection, no reference counting needed.



How does it look like?
======================


### Example: stateful loop

    ```
    average as fn [Number]: Number =
        fn numbers:

        # The core function `uni` transforms an immutable value in a unique one
        # Unique values can be changed in place, ie, "mutated"
        !total as !Number =
            uni 0

        !count as !Number =
            uni 0

        List.each numbers fn number:
            @total += number
            @count += 1

        # Most algebraic operators accept both immutable and unique values
        # Also in Squarepants division by 0 yields 0
        @total / @count
    ```


### Example: File IO

    ```
    logToFile as fn @IO, Text: Result IO.Error None =
        fn @io, content:

        IO.openFile @io IO.Append "blah.log"
        >> isOk fn !fileDescriptor:

        IO.writeFile @io content @fileDescriptor

        # fileDescriptor is automatically closed here
    ```


Why do we want mutability?
==========================

* Faster number-crunching

* Some algorithms are easier to express with mutability

* Can replace several monads (State, IO, Random...)
  - Monads are trickier to understand for newcomers
  - Monads cannot be easily composed
  - Changing a piece of code to use monads often requires re-arranging a lot of code.

With uniqueness typing, we also get:

* Opt-in manual control of memory allocation

* Rust-like lifetime check of resources

* Easier FFI with mutable state

* Statetypes



Design requirements and considerations
======================================

* Forbid global uniques

* Prevent losing references to uniques: we should always know exactly when to deallocate one

* Mutation should visibly stand out in the code

* All things being equal, a system that it is easy to understand is better than a system that is powerful



Specification
=============


Terminology
-----------

Values in Squarepants can be either "unique" or "immutable".

Unique values must be referenced by exactly one variable at the time, but they can be "mutated".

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
        # But here `x` is now transferred, so we get a compiler error!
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


* Types that contain uniques cannot be made Opaque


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
    x @= incrementByOne x
    ```


* Recycling functions are defined by replacing the `!` in the argument with an `@`, and must guarantee
  that at the end of their execution the recycled unique is non-spent.

    ```
    aFunction as @Int: None =
        @a:

        a @= a + 1

        None
    ```

  In both the type annotation and the definition parameter, `@` flags the argument as recycled.
  The `@` automatically implies `!`.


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
        list >> List.map fn item:
            @m += 1
            item + 2

        |
        |
        v

    result & m =
        list >> List.map m fn item, m:
              item + 2 & m + 1
    ```

  This means that the function can be used only in the scope where the unique is declared,
  because otherwise it would not be possible to pass it.


* We say that a function that recycles any unique belonging to an ancestor scope (ie, any unique other than its own argument or those declared in its own closure) *requires* that unique.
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
    addFunctions as fn @Array (fn Int: Int): None =
        fn @functions:

        @x =
            uni 1

        f as fn Int: Int =
            fn n:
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
        fn n:
        @x += a

    !y =
        x

    # This will cause a compiler error, because `x` is consumed
    f 0
    ```


Records
-------

* All the attributes of a unique record are unique, and all attributes of an immutable record are immutable.

* Type definition:
    ```
    !r as !{ x as Int, y as Int }
    ```

* Instance definition:
    ```
    !r = { x = uni 0, y = uni 1 }
    ```

  Shorthand:
    ```
    !x = uni 0
    !y = uni 1
    !r = { x, y }
    ```

* Pattern unpacking:
    ```
    !{ x = x, y = y } = r
    ```

  Shorthand:
    ```
    !{ x, y } = r
    ```

* Record access
    ```
    # r is consumed???
    r.x
    ```

  ISSUE: this seems really useless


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



---> minor, non-blocking issue <---
An important use for records is as named arguments for function parameters.

With the system currently specced, we can't directly recycle, we need manually re-assign the uniques

    ```
    !uniqueA = ...
    !uniqueB = ...

    !record = { uniqueA, uniqueB }

    someFunction @record

    { uniqueA, uniqueB } @= aRecord
    ```

This is not ideal, but maybe not too big of a deal either?



Unions
------

* If an union value is unique, then all the arguments of its constructor must also be unique
* If an union value is immutable, then all the arguments of its constructor must also be immutable


* Type annotation
    ```
    !x as !SomeUnion Int
    ```

  ISSUE:

    union Something meh =
        , A meh
        , B meh

    !x as !Something Int =
        uni (A 0)


  Is there any value in allowing a constructor to be unique-only?



* Instance definition:
    ```
    !x =
        SomeConstructor (uni 0)
    ```

* Pattern unpacking:
    ```
    try x as
        , SomeConstructor !someNumber:
            ...
    ```


  ISSUE: I don't know a priori the uniqueness of the pattern!
    ```
    try some expression as
        Constructor1:
            ...

        Constructor2 SomeOtherConstructor:
            ...
    ```
    How do I infer the uniqueness of `some expression` here?
    (Have the same problem with if..then)

      ----> Easy and super ugly solution is to have a `try!` and `if!` versions that make it obvious that the expr is unique.


Function polymorphism
---------------------


Result error payload =
    <
    or Ok payload
    or Err error
    >

openFile as fn @IO: !Result IO.Error IO.File
>> onOkUni !file:

onOk as (fn a: Result error b): Result error a: Result error b
onOK as (fn !a: Result error b): !Result error a: Result error b





---> This is probably something I can implement afterwards if I actually need it <---

    ```
    map as (a: b): Maybe a: Maybe b with a, b ImmutableOrUnique =
        ...
    ```

    * can't be duplicated
    * can't be reassigned
    * can't be recycled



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

