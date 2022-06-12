http://edsko.net/2017/01/08/linearity-in-haskell/
https://clean.cs.ru.nl/download/html_report/CleanRep.2.2_11.htm


Reverse everything
==================


Issues
------

* Do I need :1, or can I just use @(a -> b)? Which one is more complicated? -_-

* How do I implement the "don't leave the scope" rule (see below?)

* It is complicated to explain


Syntax
------
    @ -> values of this type are mutable

    : -> normal functions can take mutables, in which case they are guaranteed NOT to consume them

    :! -> this function takes a mutable and is guaranteed to consume it

    :1 -> this function will be consumed when it's evaluated


Rules
-----

    => Any function that *consumes* a mutable (excluding its own argument) must be :1

    => A function that recycles a variable cannot leave the scope where that variable was declared
          ----> How do I actually implement this?


Library
-------

    # This function (just like serializers) can't work on certain system types (say GPU Textures or file descriptors!)
    mut as a: @a


    Array.init as Int: (Int: @item): @Array item

    Array.getCopy as (item: @item): Int: @Array item: Maybe @item

    Array.pullOut as Int: @Array item: Maybe @item

    Array.push as @Array item: @item:! None


    average as [Number]: Number =
        ls:

        total = mut 0
        count = mut 0

        funz as Number: None =
            n:
            @total += n
            @count += 1

        List.each ls funz

        total / count

