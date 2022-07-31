

Squarepants mutability is loosely based on https://en.wikipedia.org/wiki/Uniqueness_type

Mutable variables can be "consumed" and re-assigned.

They are guaranteed to be unique.

The rules for this mutability system are not trivial, but they are designed so that the overwhelming majority of actual use cases *are* easy to understand; rather than explaining all the rules to a new user the design relies on the compiler to give meaningful feedback whenever a rule is violated, so that the user can learn "as they go".

All the crunching is done at compile time, which means the run-time does not need to keep track of allocation/destruction: no garbage collection, no reference counting needed.


How does it look like?
======================

### Example: keeping state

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

        # Most algebraic operators accept both mutable and immutable values
        @total / @count


### Example: File IO

    logToFile as @IO: Text: Result IO.Error None =
        @io: content:

        IO.openFile @io IO.Append "blah.log"
        >> isOk @fileDescriptor:

        IO.writeFile @io content @fileDescriptor

        # fileDescriptor is autoamtically closed here



Why have mutability?
====================

* Faster number-crunching

* Opt-in manual control of memory allocation

* Some algorithms are easier to express with mutability

* Rust-like lifetime check of resources


How do we keep mutability sane?
===============================

* Forbid global mutables

* Prevent losing references to mutables: we should always know exactly when to deallocate them

* Mutations and mutable variables should visibly stand out in the code

* A system that it is easy to understand is better than a system that is powerful


Specification
=============

### Syntax rules:

* Any non-function type can be flagged as mutable:
```
    @Text

    @{ x as Int, y as Int }

    Result Text @Int

    @Maybe Text
```

* Functions can take mutable arguments and return mutable values:
```
    @Int: b

    a: @Text

    @a: @Int
```
  Functions themselves cannot be mutable: you cannot have `@(a: b)`.


* Mutable variables are declared with the prefix `@`
```
    @mutableVariable =
        someMutableExpression

    { @x, y } =
        { x = anotherMutableExpression, y = 1 }

    { x = @x, y } =
        { x = anotherMutableExpression, y = 1 }
```

* Variables whose type contains a mutable are treated as mutable
```
    @a as { x as Int, y as @Int } =
        { x = 1, y = mut 0 }

    @b as Maybe @Text =
        Just (mut "blah")

    @c as [@item] =
        []
```

* The function `mut as a: @a` can be used to create a mutable copy of an immutable value
```
    @aMutableNumber as @Int =
        mut 1
```
  In the future, there might be a hardcoded typeclass for types that cannot be copied via `mut`?


### Uniqueness

* When a mutable is referenced, it is "consumed": referencing it again will produce an error
```
    @x =
        mut 1

    y =
        x + 1   # This "consumes" x

    z =
        x + 1   # <--- Compiler error: you can't use `x` because it was consumed!
```

* A consumed variable can be re-assigned, but must keep the same type
```
    @x =
        mut 1

    y =
        x + 1

    @x =
        mut 2

    z =
        x + 1
```

    ---> ISSUE <---
    Maybe the re-assignment syntax should be different than the definition one?
    The risk is that if the original definition is removed, the re-assignment silently becomes a definition
    instead of causing an error.


* There are two kinds of lambdas:
    1) "Normal": if its argument is mutable, the lambda is guaranteed to re-assign the mutable for every time it is consumed.
    2) "Consuming": if its argument is mutable, the lambda is guaranteed to consume it one more time than it re-assigns it.

  When the lambda **re-assigns** its argument, it must declare the argument as a mutable.
```
    mutate as @Int: None =
        @theMutableArgument:
        ...
```
  The call must also clearly flag the expression as mutable:
```
    @a =
        mut 1

    mutate @a
```

  When the lambda **consumes** its argument, it must be defined with `:-`
```
    consume as { x as @Int, y as Int }:- None =
        { @x, y }:-
        ...
```
  The call does not need any special syntax:
```
    @a =
        mut 1

    consume a
```


* A tyvar can have the `CanBeMutable` hardcoded typeclass:

```
    SomeType a with a CanBeMutable
```

  In which case `a` must satisfy both rules for mutables and rules for immutables.

  In particular:

```
    a:- result with a CanBeMutable
```

  is compatible with both `immutable: result` and `@mutable:- result`

  This is necessary to allow functions like

```
    map as (a:- b): Result error a:- Result error b with a CanBeMutable
```

  Likewise

```
    a: result with a CanBeMutable
```

  is compatible with both `immutable: result` and `@mutable: result` (ie, the mutable version is non-consuming)



### Sanity rules:

---> ISSUE <---
How do I prevent:

    @a = mut 0

    someFunction @a @a

Maybe something like "every let..in can use a mutable only once?"



* Globals cannot be mutable


* Lambdas cannot consume (without re-assigning) mutables from an ancestor scope
```
    @x =
        mut 1

    f =
        y:
        someFunction x # <--- Compiler error: `f` cannot consume `x`
```

* Mutable types cannot contain functions (but free tyvars are ok)
```
    @f =
        x: x # <--- Compiler error: mutables cannot contain functions
```

* A let..in that declares a mutable can't return anything that contains a lambda (a free tyvar is fine)
```
    scope =
        @x =
            mut 0

        { f = y: y } # <--- Compiler error: can't return functions after you declared a mutable
```

### if..then, try..as


* If any of the branches of an if..then or a try..as **consumes** a mutable, then it is considered consumed in all other branches.
```
    @x =
        mut 1

    z =
        if someCondition then
            x + 1
        else
            0

    x # <--- Compiler error: `x` was consumed in the True branch of the if
```

* If any of the branches of an if..then or a try..as **re-assigns** a consumed mutable, then all branches must re-assign it.

```
    @x =
        mut 1

    x

    if someCondition then
        @x =
            mut 1
    else
        0 # <--- Compiler error: this branch should re-assign `x` too
```

### Records


*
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

  ---> ISSUE <---

  Problem: checking this requires knowing that record.y is immutable.

  As a solution, we can infer that `record.y` is in fact immutable and produce an error otherwise.
  This means that you can't consume a whole record by just accessing a single attribute, which is probably good?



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


  ---> ISSUE <---

  Using mixed records for function params is impractical.
```
    alias SomeFunctionPars = {
        , aMutablePar as @Int
        , anImmutablePar as Int
        }

    someFunction as SomeFunctionPars: None =
        { @aMutablePar, anImmutablePar }:

        ...

    blah =

        @x =
            mut 1

        @pars = {
            , aMutablePar = x
            , anImmutablePar = 0
            }

        someFunction pars

        # Can I unpack `pars` into `x`?
        { aMutablePar = @x } =
            pars
```



### Unions


* The last lambda of a constructor, and only that, is consuming and only its argument can be mutable

  Given the standard Maybe and Result types:

  `Just as a:- Maybe a with a CanBeMutable`

  `Nothing as Maybe a with a CanBeMutable`

  `Ok as a:- Result error a with error, a CanBeMutable`

  `Err as error:- Result error a with error, a CanBeMutable`





  Given

```
union Blah a b =
    , First a b
    , Second b a
    , Third b Int
```

  then:

  `First as a: b:- Blah a b with b CanBeMutable`

  `Second as b: a:- Blah a b with a CanBeMutable`

  `Third as b: Int:- Blah a b with a CanBeMutable`

  This implies that for the type `Blah Int @Int` it is not possible to instantiate `Second` and `Third`.

  Likewise `Blah @Int Int` cannot instantiate `First` and `Blah @Int @int` has no instances at all!


  ----> Actually, the compiler will reject this, because constructors use both `a` and `b` in their non-last
  arguments, and they cannot be mutable!









```
union Meh a =
    Meh Int (Maybe a)

Meh as Int: @Int:- Meh
```




NOTE:

  `Maybe @Int` and `@Maybe Int` are functionally the same.

  However

  `@Result error payload` and `Result error @payload` are not.

  In the first case, the result is unpacked to a mutable error.
  Unpacking the second instead yields an immutable error.


    @result as Result error @Int =
       Ok (mut 1)


    try result as
        Ok @payload:
            ...

        Err error:
            ...





Test cases
==========


PREVENT: loss of reference
--------------------------

`increment` can be executed arbitrarily, there is no way to decide when `counter` should be deallocated.


    variantA =
        @counter =
            mut 0

        increment =
            None:
            @counter += 1

        increment


    variantB =
        @aFunctionArgument:

            @counter =
                mut 0

            @sacrifical =
                mut None

            increment as @(None: None) =
                None:
                    sacrifical
                    @counter += 1

            @aFunctionArgument @= increment


PREVENT: multiple consumes
--------------------------

    aFunction =
        @consumeMe:! somethingElse:
        ...

    aScope =
        @mutable = ...

        partiallyApplied =
            aFunction mutable

        partiallyApplied None
        partiallyApplied None
        partiallyApplied None


PREVENT: multiple consumes 2
----------------------------

    d =
        count =
            mut 0

        List.each list item:
            count


ALLOW: functions that consume not-at-the-end?
---------------------------------------------

    aFunction =
        @mutable:! somethingElse:
            consumeTheMutable mutable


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

