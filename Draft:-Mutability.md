
http://edsko.net/2017/01/08/linearity-in-haskell/
http://edsko.net/pubs/thesis.pdf


Rationale
---------

It is less powerful than monads, but it is more accessible and composes better



Uniqueness typing
-----------------

* Types can be declared as "unique"


* Referencing a unique variable "consumes" it


* Referencing an already consumed variable causes a compiler error


* "When we construct a function with unique elements in its closure that function itself must be unique."


Reassignment
------------

* A consumed unique can be re-assigned, becoming available again.

  ----> ISSUE <----
  Should re-assignment be directly available to the user?


* A lambda that consumes and re-assigns any unique but its argument is "tainted" by that unique


* The return value of a call with a tainted arg is tainted

  ---> ISSUES <---
  What about other kinds of expressions that contain tainted values?


* Tainted values cannot be returned or assigned to uniques


* Tainted expressions cannot be evaluated at a point where the unique that taints them is consumed


Mutation
--------


The definition:


    funz as a: @b: c: @d:! e: f =
        ...


Is equivalent to

    funz as a: 1b: c: 1d: { return as e: f, 2 as b, 4 as c }
        ...


And the call

    funz a @b c @d! e

is equivalent to

    let
        { return, 2 = b, 4 = d } =
            funz a b c e
    in
    return



---> ISSUE <---

Is this just syntactic sugar?
  Problem: how do I optimize the record away?


---> ISSUE <---
Which syntax do I use for "re-assign all uniques here"?




Core idea
---------

We have uniqueness typing, plus the formal pseudo-syntactic sugar:


The code:





should be understood as:

    funz as a: 1(b): c: 1(d): { r as e: f, 2 as 1(b), 4 as 1(c) } =
        ...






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


We can say that any lambda that consumes or reassigns a variable outside its internal scope is "tainted".
Tainted lambdas cannot be returned and cannot be contained in uniques.

How do I track this tho?
How do I actually allow List.each to use its tainted argument while at the same time prevent it from returning it?




