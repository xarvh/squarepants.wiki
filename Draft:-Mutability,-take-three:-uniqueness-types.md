
http://edsko.net/2017/01/08/linearity-in-haskell/

https://clean.cs.ru.nl/download/html_report/CleanRep.2.2_11.htm


----> NOTE <----

This is a draft and I use it mostly for my personal notes.

They are not meant for public consumption and I may change or discard them entirely.

You've been warned.



Mutability, take 3: Reverse everything
======================================



feedback from Csaba
  * "this will make the variable mutable"
  * re-assigning is confusing?
  * will turn an immutable value (0) into a mutable value initialized to 0




Dive in
-------


    average as [Number]: Number =
        numbers:

        # We can declare mutables like any other variable
        # The core function `mut` transforms an immutable value in a mutable one
        total =
            mut 0

        count =
            mut 0

        List.each numbers number:
            total += number
            count += 1

        # Algebraic operators work with both mutables and immutables
        # but this is not the case for most functions
        total / count


    ###


    mutablePoint =
        mut { x = 0, y = 0 }


    # We can mutate a record's attributes directly
    mutablePoint.x += 3


    # Doing pretty much anything with a mutable other than passing it to a function
    # will "consume" it, which means that if you try to use it again the compiler
    # will complain.
    #
    # For example, this code consumes `mutablePoint`:
    mutablePoint2 =
        mutablePoint

    # If we try to use `mutablePoint` here we'll get a compiler error
    # This is actually very good because it prevents two variables to share the same
    # memory, which means we can make our code very efficient.

    # We can use this to unpack a mutable
    { x, y } =
        # This consumes `mutablePoint2`
        mutablePoint2

    # If a variable was consumed, we can re-assign it:
    mutablePoint =
        # This consumes x and y!
        { x, y }

    # Under the hood, when a function "mutates" a variable, it is actually
    # just consuming and reassigning it.


    ###


    TODO

    * Explain type annotations

    * Explain mutables containing immutables





    # Mutable variables can contain immutable values
    halfMutablePoint =
        { x = mut 0, y = 0 }

    # we can mutate .x as normal
    halfMutablePoint.x += 3

    # we can ...









Issues
------

* Maybe.map as (a:! b): Maybe a:! Maybe b with a, b CanBeMutable
  SPCore/Number.divideBy as Number a: Number b: Number c with a, b CanBeMutable

  ---> Until I fix this, I can probably use `SPCore/Number.get as @Number: Number`


* Do I want `@` when passing a mutable and `!` when consuming it?
    --> Easier to see what is happening without knowing a function's annotation
    --> Harder to see when a mutable is NOT being mutated: `@a / @b`
    --> More complexity
    --> For now, it's better to NOT do it and add it later once I can get other people
          to actually test it.


* How do we define .attribute?

    r = { x = 0, y = mut 0 }

  does `r.x` count as an evaluation of `r`?

    .attribute as { @record with attribute as a }: @a =
        record:

        record.attribute = f record.attribute



General rules
-------------

* You can flag type expressions as "mutable"

* A variable whose type contains a mutable is "consumable"

* Evaluating a consumable variable "consumes" it, which means that the compiler will complain if you try to evaluate it again.

* Consumed variables can be re-assigned, as long as the type is unchanged.

* A function that re-assigns a variable cannot leave the scope where that variable was declared.
    "non returnable": *recycles* a locally defined mutable OR refers to another "non returnable"

*  ---> Alternative to the above?: a function cannot re-assign a variable outside its scope, ie
```
    x = mut 0
    x
    f = blah:
        x = 1   # This is an error. Is it sufficient?
```
however
```
    x = mut 0
    f = blah:
        x += 1  # This is not an error because we're recycling it?
 
```


* Any function that *consumes* a variable (that is not its own argument) must be itself mutable: `@(a: b)`



Specific rules
--------------

* Global variables can't be mutable.

* if..then and try..as:
    If a variable is consumed in any branch, then it is considered consumed in all other branches.
    If an *already consumed* variable is re-assigned in any breanch, then it must be re-assigned in all branches.
    (A branch can consume and re-assign a variable without this affecting other branches).



Syntax
------

* `@` Flags type expressions as "mutable".

* `:` Normal functions can take mutables, in which case they are guaranteed NOT to consume them.

* `:!` If the argument of this function is mutable then the function will consume it.



Library
-------

    # This function (just like serializers) can't work on certain system types
    # (say GPU Textures or file descriptors!)
    mut as a: @a

    Array.init as Int: (Int: @item): @Array item

    Array.getCopy as (item: @item): Int: @Array item: Maybe @item

    Array.pullOut as Int: @Array item: Maybe @item

    Array.push as @Array item: @item:! None

    File.open as Text: File.Mode: IO @FileDescriptor



Example: average
----------------

    average as [Number]: Number =
        ls:

        total = mut 0
        count = mut 0

        List.each ls n:
            total += n
            count += 1

        total / count



Example: File IO
----------------

    writeLog as IO Text =

        IO.openFile "blah.log" IO.ModeWrite
        >> IO.onOk fileDescriptor:

        IO.write "first line\n" fileDescriptor
        >> IO.onOk None:

        IO.write "second line\n" fileDescriptor
        >> IO.onOk None:

        # The file descriptor is closed automatically at the end of the scope
        # when the only reference to it, in this case `fileDescriptor`, is
        # discarded.
        IO.return "All done!"



Example: Unions
---------------

    Just xxxxx



Example: record
---------------

    alias Point =
        { x as Int, y as Int }

    f =
        mutablePoint as @Point =
            mut { x = 1, y = 2 }

        mutablePoint.x += 2

        xCoordinate as Int =
            Number.copy mutablePoint.x

        mutableArray as Mut (Array Point) =
            Array.init 10 { x = 0, y = 0 }

        maybePoint as Maybe Point =
            Array.getCopy pointClone mutableArray 4




==================================

  # Questa va bene:
  f as @Int: Int: Int =

    mutable:

        meh:
          mutable += 1
          meh


  # Questa NON va bene!!!
  f as Int: Int =

    # `mutable` is "locally defined"
    mutable =
      mut 0

    x =
      meh:
      mutable += 1
      meh

    # Non posso ritornare x, perche' x contiene un riferimento a un non-ritornabile
    x

