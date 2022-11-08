
* Record patterns should support `{ with x = ... }`

* Allow annotating literal record attributes `{ a as Int = 3 }` and lambda parameters `fn a as Int: a + 1`

* Error positions span from the start of a block and continue till the start of the next block rather than stopping before the newlines!

* lambdas can't unpack records?
    { blah }: xxx

* Add test for triple quotes containing quotes

* Add tests for Text functions

* Add test: variable names and attr names cannot contain `/`

* an inline lambda can't continue on a NewSiblingLine?
    value
    >> List.map x: blah
    >> sblorp


* lexer doesn't like sibling with nested statements?
        , valueTest
            """
            for
            """
            _:
                []
                    >> Hash.for (Hash.fromList [Just True & 2, Nothing & 4]) k: v: a:
                        (v & k) :: a
                    >> List.sortBy Tuple.first

* Parser test

        here as Parser Int =
            Parser.here >> andThen tokens:
            Parser.accept
                (try tokens as
                    Token mod start end :: rest:
                        start

                    []:
                        0
                )


* parser sbarella con

    s =
        env & []
        >> List.for block statement: (envX & depsAccum):
            statementDependencies envX statement
            >> Tuple.mapSecond (merge depsAccum)
        >> Tuple.second


* Non-auto curried syntax

    ```
    # Unique
    @Int
    @(A: B)

    # Definition
    fun = a, Constructor x y, { r, p = q }:

    # Annotation
    fun as A, Union B C, { r as R, p as P }:

    # Call
    fun a (Constructor x y) { r, p }

    # Union Constructor
    Constructor A B C
    ```

    `call _ x _` ----> `a, b: call a x b`
    `try _ as ...` ----> `x: try x as ...`

* This complains that 
```
record is missing attrs:       
  UnifyReason_AttributeAccess ("      ")
```
```
 a as { b as Number } =
   { b = 3 }

 x =
    { a with
    , b =
       .b
    }
```

