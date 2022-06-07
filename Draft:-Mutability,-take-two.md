THESE ARE PERSONAL NOTES

Chances are that it's a bad idea and I'll make nothing of it.







PROBLEM: I need a consuming and a non-consuming Maybe.map?

    map as (a::: b): Maybe a::: Maybe b =
        f: maybe:

        try maybe as
            Nothing:
                Nothing

            Just a:
                f a









* RULE: `@` in front of a type makes that type mutable

  Mutable types are their own thing and are not compatible with their non-mutable counterparts.

    @Int

    @Maybe Int

    @{ x as Int, y as Int }

  => Types can be partially mutable:

      Maybe @Int

      { x as @Int, y as Int }


  => Variables that contain mutable types are called "mutables"


  => The `@` unary operator transforms an immutable into a mutable

    # The type of `@` is `a: @a`

    x as @Int =
        @1


  => Functions can be used to mutate values:

    increment as @Int: None =
        n:
        n += 1

    x as @Int =
        @10

    increment x
    increment x

    # ---> x contains 12


* RULE: Mutable types can contain free type variables, but can't explicitly contain functions

    # These work
    x as @payload = ...
    y as @Maybe payload = ...
    z as Maybe @payload = ...

    # These result in a compiler error
    x as @(a: b) = ...
    y as @Maybe (a: b) = ...
    z as Maybe @(a: b) = ...



* RULE: Whenever a mutable is referenced outside a function call, it is "consumed", which means it can't be used any more in the scope

    x as @Int =
        @1

    # This will consume x
    y = x

    # From here on, `x` is not available any more!

    # This will cause a compiler error, because `x` was consumed!
    z = x

  - Another example:

    t as @Text = @"blah"

    # This consumes `t`
    try t as
        "meh":
            # This is an error, because `t` was consumed above
            s = t

        default:
            # This works, but `default` is consumed
            s = default

  - Packing:

    x @= 1

    # This consumes x
    maybe = Just x

    # This is an error, because `x` is not available any more in this scope
    x += 1


    y @= 2

    # This consumes y
    record = { x = 1, y = y }


  - Unpacking:

    record as { mut as @Int, imm as Int } = ...

    { mut, imm } = record

    # This produces an error, because `record` has been consumed and cannot be used any more
    doStuffWith record


  Same with try..as:

    maybeMutable as Maybe @Int = ...

    try maybeMutable as

        Nothing:
            # This is an error, maybeMutable has been consumed
            maybeMutable

        Just n:
            # Same as above
            maybeMutable

            # Note that `n` is mutable. =)


* RULE: functions declared with `:::` consume their argument (if the argument is mutable).

    #TODO find a better operator, `:::` is horrible

    consumer as Int::: None =
        n:
        None

    f =
        n @= 1

        # This works normally
        n += 1

        # After this statement, `f` can't use `n` any more
        consumer n

        # This is a compiler error, because `n` was "consumed"
        n += 1


* RULE: Functions that declare or consume mutables cannot return functions

    # This is a compiler error
    f as @Int::: Int: None =
        mut: imm:
        mut += imm

    # This works
    f as Int: !Int: None =
        imm: mut:
        mut += imm

    # Multiple consumed mutables must be packed together
    consumesMany as Int: { consumedOne as @Int, consumedTwo as @Text } !: None = ...





* TODO Examples of library functions:

    Number.fromMutable as @Number n: Number n
    Number.set as Number n: @Number n: None

    Array.fromList as [item]: @Array item
    Array.init as Int: (Int: item): @Array item
    Array.get as Int: @Array item: Maybe item

    Posix.open as Text: IO @FileDescriptor


#
# replace `push`
#
# copy will use SPCore.toMutable
moveToEnd as !a: @Array a: None
copyToEnd as a: @Array a: None

#
# replace `set`
#
# return the previous item if available
moveTo as Int: !a: Array a @: Maybe @a
copyTo as Int: !a: Array a @: Maybe @a

#
# replace `pop`
#
moveFromEnd as @Array a: Maybe @a
copyFromEnd as (@a: b): @Array a: Maybe b, with b linear?

#
# replace `get`
#
moveFrom as Int: @Array a: Maybe @a
copyFrom as (@a: b): Int: @Array a: Maybe b, with b linear?


sortBy as @Array a: (@a: b): None with b NonFunction



