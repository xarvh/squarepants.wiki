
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
