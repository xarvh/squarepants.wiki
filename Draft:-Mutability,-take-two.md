

### RULE: `@` in front of a type makes that type "mutable"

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


### RULE: Mutable types can contain free type variables, but can't explicitly contain functions

    # These work
    x as @payload = ...
    y as @Maybe payload = ...
    z as Maybe @payload = ...

    # These result in a compiler error
    x as @(a: b) = ...
    y as @Maybe (a: b) = ...
    z as Maybe @(a: b) = ...

=> Why? This is to make it easier for the compiler to keep track of all mutables



### RULE: Referencing a mutable will "consume" it, which means it can't be used any more in the scope

    x as @Int =
        @1

    # This will consume x
    y = x

    # From here on, `x` is not available any more!

    # This will cause a compiler error, because `x` was consumed!
    z = x

=> Why? This allows mutables to be safely passed around and automatically destroyed when they are not needed any more

Another example:

    t as @Text = @"blah"

    # This consumes `t`
    try t as
        "meh":
            # This is an error, because `t` was consumed above
            s = t

        default:
            # This works, but `default` is consumed
            s = default

Packing:

    x @= 1

    # This consumes x
    maybe = Just x

    # This is an error, because `x` is not available any more in this scope
    x += 1


    y @= 2

    # This consumes y
    record = { x = 1, y = y }


Unpacking:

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


### RULE: Functions that declare or consume mutables cannot return functions

    # This is a compiler error
    f as @Int: Int: None =
        mut: imm:
        mut += imm

    # This works
    f as Int: @Int: None =
        imm: mut:
        mut += imm

    # Multiple consumed mutables must be packed together
    consumesMany as Int: { consumedOne as @Int, consumedTwo as @Text }: None = ...

=> Why? This is another rule that makes it easier for the compiler to keep track of the mutables...


### RULE: functions declared with `:::` DO NOT consume their argument

=> This means that they can only call other non-consuming functions!

=> TODO find a better notation, `:::` is horrible


    increment as @Int::: None =
        n:
        n += 1

    x as @Int =
        @10

    increment x
    increment x

    # Here `x` is still available and contains 12!

=> This is just very handy and turns Squarepants into a semi-imperative language



### Example: basic library functions

    Number.lock as @Number n::: Number n
    Number.set as Number n: @Number n::: None

    Posix.open as Text: IO @FileDescriptor


### Example: function to manipulate mutable Arrays

    # "move" functions consume ther argument but are faster
    # "copy" functions accept immutables but need to make a memory copy of it
    #
    # This added complexity allows us to see and control how the memory is used!

    #
    # Equivalent to JS `array.push(something)`
    #
    moveToEnd as @Array a::: @a: None
    copyToEnd as @Array a::: a: None

    #
    # Equivalent to JS `array[index] = something`
    #
    # if there was already an item at that index, return it
    moveTo as Int: Array a @::: @a: Maybe @a
    copyTo as Int: Array a @::: @a: Maybe @a

    #
    # Equivalent to JS `array.pop()`
    #
    moveFromEnd as @Array a::: Maybe @a
    copyFromEnd as (@a: b): @Array a::: Maybe b

    #
    # Equivalent to JS `array[index]`
    #
    moveFrom as Int: @Array a::: Maybe @a
    copyFrom as (@a: b): Int: @Array a::: Maybe b


    sortBy as @Array a::: (@a: b): None with b NonFunction

