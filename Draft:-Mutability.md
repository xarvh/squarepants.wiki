
http://edsko.net/2017/01/08/linearity-in-haskell/
http://edsko.net/pubs/thesis.pdf


Rationale
---------

It is less powerful than monads, but it is more accessible and composes better









---->

    if i remove auto-curry, how do I know, in a function call, where the mutables are re-assigned?
    ---> I need a special syntax even with auto-curry!?



    funz a b c d @ e



    # will complain if funz is called with insufficient arguments (auto-curry does not work!)

    funz as A: @B: C: @D @: E: F




    funz as A, @B, C, @D @: E: F



is equivalent to

    let
        { return, 2 = b, 4 = d } =
            funz a b c e
    in
    return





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
  => whatever is easier to code


* A lambda that consumes and re-assigns any unique other than its argument is "tainted" by that unique


* The return value of a call with a tainted arg is tainted

  ---> ISSUES <---
  What about other kinds of expressions that contain tainted values?

    , LiteralNumber Pos Number
    , LiteralText Pos Text
    , Variable Pos VariableArgs
    , Constructor Pos Meta.UniqueSymbolReference

    , Lambda Pos Parameter Expression
    , Call Pos Expression Argument
    , Record Pos (Maybe VariableArgs) (Dict Name Expression)
    , LetIn ValueDef Expression
    , If Pos {
        # we use the if also to get lazy ops and compacted compops, so even if the syntax does
        # not support statement blocks inside if condition, it's useful that the AST can model it.
        , condition as Expression
        , true as Expression
        , false as Expression
        }
    , Try Pos Expression [Pattern & Expression]




* Tainted values cannot be returned or assigned to uniques


* Tainted expressions cannot be evaluated at a point where the unique that taints them is consumed


Mutation
--------


Defining a function that mutates its arguments (b as 1B) and (d as 1D):

    funz as A: @B: C: @D:; E: F =
        a: @b: c: @d:

            #can reference b and d here

        e:
            # can NOT access b or d here
            blah


Calling the function:

    funz a @b c @d; e


The `;` denotes the point where the mutables are re-assigned and won't be available any more in the scope.

Functions that mutate their arguments cannot be auto-curried; partial calls before the `;` will result in a compiler error.


