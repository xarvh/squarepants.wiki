
Squarepants implements [uniqueness typing](http://edsko.net/2017/01/08/linearity-in-haskell/) and uses it to manage in-place mutation, track variables lifetime and manage side effects.

Uniqueness typing allows Squarepants to ensure that, at any given time, there is only a single reference to a particular item.

All the crunching is done at compile time, which means that, for unique values, the run-time does not need to keep track of allocation/destruction: no garbage collection, no reference counting needed.


How does it look like?
======================


---> TODO <---




Rationale
=========

* Faster number-crunching

* Opt-in manual control of memory allocation

* Some algorithms are easier to express with mutability

* Rust-like lifetime check of resources

* Uniqueness typing can be used in place of different monads (State, IO, Random...)
  - It is easier to understand for newcomers
  - It does not require a dedicated syntax, which means it's easier to insert it post-hoc in larger pieces of code without having to rewrite everything.
  - However, it is less flexible than monads



Design requirements and considerations
======================================

* Forbid global mutables

* Prevent losing references to mutables: we should always know exactly when to deallocate them

* Mutations and mutable variables should visibly stand out in the code

* All things being equal, a system that it is easy to understand is better than a system that is powerful



Specification
=============


Uniqueness typing
-----------------

* Types can be flagged as "unique"

    1,Int

    1,{ x as Int, y as Int }

    { x as Int, y as 1,Int }

    1,Maybe Int


* A variable whose type contains at least a (non function argument) unique, is treated as unique

* Referencing a unique variable in any way "consumes" it

    @x = 1

* Referencing a consumed variable causes a compiler error

* "When we construct a function with unique elements in its closure that function itself must be unique."






Reassignment
------------

* A consumed unique can be re-assigned, becoming available again.

  ---> FUTURE <---
  For the time being, re-assignment will not be directly available to the user.
  At least for now, re-assignment will happen only under the hood via mutability.

  A function `update as @a: (1,a: 1,a):; None` is made available.

* A lambda that mutates any unique other than its argument is "tainted" by that unique

* Any lambda constructed by an expression that includes a tainted value is itself tainted

* Tainted values cannot be returned or assigned to uniques

* Tainted expressions cannot be evaluated at a point where the unique variable that taints them is consumed


Mutation
--------

* A function can be defined to mutate its arguments:

    funz as A: @B: C: @D:; E: F =
        a: @b: c: @d:;

            # `b` and `d` can be referenced here...

            ...

            # If `b` or `d` are consumed at the end of the lambda, the compiler will complain.
        e:
            # ...but not here


* The function will be called as:

    funz a @b c @d; e


* In both the type annotation and the implementation, `@` flags the argument for re-assignment.
  If the type is not unique already, it will be made wholly unique.

* The `:;` flags the lambda after which the flagged uniques are re-assigned.

* The `;` in the call does the same.

For example, assuming `funz2 as @a: @a:; @a:; a`

    funz2 @a @a; @b

is invalid, because the second reference to `a` happens while the first reference has already consumed it.

At the same time:

    funz @a @b; @b

is valid, because the second `b` is referenced after the first has been re-assigned.

* Functions that mutate their arguments cannot be auto-curried; partial calls before the `;` will result in a compiler error.


