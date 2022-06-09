Problems
========

`duplicate as Maybe a -> Maybe a & Maybe a with a Linear`?
Does it make sense to have `:::` functions without `Mut` arguments?







How does it look like?
======================


```
alias Point = { x as Int, y as Int }

mutablePoint as Mut Point =
    mut { x = 1, y = 2 }

#
# `Mut` flags a type as "mutable".
#
# `mut as a: Mut a` is a core function that allows us to create a mutable variable from an immutable one.
#


mutablePoint.x += 3

# mutablePoint now is { x = 4, y = 2 }

xCoordinate as Int =
    # Number.copy has type `Mut Int: Int`
    Number.copy mutablePoint.x

# => `xCoordinate` now contains 4

mutableArray as Mut (Array Point) =
    # `Array.init` has type `Int: item: Mut (Array item)`
    Array.init 10 { x = 0, y = 0 }

#
# This creates a memory copy of element #4 of the array.
# The array is not modified in any way.
#
# TODO: explain why we need pointClone!
#
# `pointClone` has type: `@Point: @Point`
#
maybePoint as Maybe Point =
    Array.getCopy pointClone mutableArray 4

#
# This instead *removes* item #4 from the array and returns it
# The array will be one element shorter.
# This means that there is no need to make a copy, which saves memory.
#
maybeMutablePoint as Maybe (Mut Point) =
    Array.getMove mutableArray 4

#
# Now the tricky part
#
Array.pushMove mutableArray mutablePoint

#
# pushMove does not make a copy of `mutablePoint`, it just moves the memory chunk inside the Array
#
# This means that `mutablePoint` cannot be used any more, and any reference to it past this point
# will cause a compiler error.
#
# The type of `pushMove` is `Mut (Array item): Mut item::: None`
#
# The `:::` means that the function will "consume" its mutable argument.
# If you try to use a variable again that has been consumed, the compiler will complain.
#
# (I hope to find a better notation than `:::` but for the time being, this is it.


mutablePoint2 as Mut Point =
    try maybeMutablePoint as

        Just m:
            m

        Nothing:
            mut { x = 0, y = 0 }


#
# Many operations consume their argument: `try..as`, `=`, all type constructors (such as `Just`)
# Don't worry too much about it, if you do anything wrong the compiler will tell you
#

#
# Another example: unpacking mutablePoint2 consumes it and gives us its component values:
#

{ x as Mut Int, y as Mut Int } =
    mutablePoint2
```


Ok but what actually are the rules behind it?
=============================================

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




### RULE: Number (Mut a) ... == Mut (Number a ...)


increment as @Int::: None =
    n:
    n += 1

x as @Int =
    @10

increment x
increment x

# Here `x` is still available and contains 12!

=> This is just very handy and turns Squarepants into a semi-imperative language

