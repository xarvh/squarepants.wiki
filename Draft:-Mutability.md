
http://edsko.net/2017/01/08/linearity-in-haskell/
http://edsko.net/pubs/thesis.pdf



Core idea
---------

We have uniqueness typing, plus the formal pseudo-syntactic sugar:


The code:

    funz as a, @b, c, @d: e =
        ...


    funz a @b c @d


should be understood as:

    funz as { 1 as a, 2 as 1(b), 3 as c, 4 as 1(d) }: { r as e, 2 as 1(b), 4 as 1(c) } =
        ...


    let
        { r, 2 = b, 4 = d } =
            funz { 1 = a, 2 = b, 3 = c, 4 = d }
    in
    r



Implicit arguments?
-------------------

    @count =
        0

    incrementBy =
        n:
        @count += n

    incrementBy 10


is understood as

    @count =
        0

    incrementBy =
        (n & @count):
        @count += n

    None & count =
        incrementBy (10 & count)

    None


Because of this, `incrementBy` can only be run if there is a @count variable available

In case of

    unique x = 0

    List.each list n:
        x = x + n

We can say that the call to `n:` can provide as named arguments all the mutables
ie, `n:` must be able to say "I need a variable called `x` from the scope before it is called.

----> This needs to be tracked in the type of a lambda
----> However, I don't want notation for it, because it should not be possible ot return them!
----> ie, this cant be expressed in the type, so it is not possible to annotate a function that returns it?





