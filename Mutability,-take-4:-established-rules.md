How does it look like?
======================


    #
    # Example 1
    #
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


    #
    # Example 2
    #
    functionThatTakesMixedParams as { @x as @Int, y as Int }: Int =
        { @x, y }:

        @x += 1

        y + @x




Why have mutability?
====================

    * Faster number-crunching

    * Better control on allocation when needed

    * Some algorithms are easier to express with mutability

    * Rust-like lifetime check of resources


How do we keep mutability sane?
===============================

    * No global mutables

    * Prevent losing references to mutables: we should always know exactly when to deallocate them

    * Mutations and mutable variables should stand out in the code

    * A system that it is easy to understand is better than a system that is powerful


Specification
=============

    * Any type can be flagged as mutable:

        @Text

        @{ x as Int, y as Int }

        @a

        @(a: b)


    * Functions can take mutable arguments and return mutable values:

        @Int: b

        a: @Text

        @a: @Int

      This is different than the function itself being mutable, such as @(a: b)


    * Non-mutable container types can contain mutables:

        { x as Int, y as @Int }

        Maybe @Text

        [@item]

      Variables whose type contains a mutable are treated as mutable


    * Mutable variables are declared with the prefix @

        @mutableVariable =
            (aMutableExpression)

        { @x, y } =
            { x = aMutableExpression, y = 1 }


    * When a mutable is referenced, it is "consumed": referencing it again will produce an error

        @x =
            mut 1

        y =
            x + 1   # This "consumes" x

        z =
            x + 1   # This produces an error


    * A consumed variable can be re-assigned, but must keep the same type

        @x =
            mut 1

        y =
            x + 1

        @x =
            mut 2

        z =
            x + 1


    * A lambda that consumes its argument without re-assigning it, must to be flagged with :!

        l =
            @a:!
            a
            None


    * mutable types cannot contain functions (but free tyvars are ok)

    * lambdas cannot consume (without re-assigning) mutables from an ancestor scope

    * A let..in that **declares** a mutable can't return anything that contains a lambda (a free tyvar is fine)

        a =
            @x =
                mut 0

            { f = y: y }    # This produces an error, because the record contains a function



    TODO...

    => Consequences:
        * The only time when a mutable is used without the `@` is when it is consumed.
        * Mutability does not need to be inferred and makes implementation simpler
        * Mutability is clearly marked and very visible

    * A mutable can be passed... ---- Recycling a mutable (also put an @ in front):

        functionThatRecycles @mutableVariable


    * if, try
    * records
    * unions
    * Maybe.map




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






