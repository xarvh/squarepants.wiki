
-----> come funziona il ri-assegnamento?


http://edsko.net/2017/01/08/linearity-in-haskell/


Formal equivalence
------------------


The code:

    funz as a, @b, c, @d: e =
        ...


    funz a @b c @d


should be understood as:

    funz as a, 1(b), c, 1(d): e & 1(b) & 1(c) =
        ...


    let
        res & b & d =
            funz a b c d
    in
    res



Implicit arguments?
-------------------

    @count =
        0

    incrementBy =
        n:
        @count += n


is understood as

    incrementBy =
        n, @count:
        @count += n

Because of this, `incrementBy` can only be run if there is a @count variable available

