
Dichiarazione union types:
```
alias Blah = <
   or Constr1 Arg1, Arg2
   or Constr2 Arg3, Arg4
   ....
   >
```





Questo codice non ha le precedenze a posto:
```
    raw =
        instance.type.raw
        >> Dict.for instance.freeUnivars originalUnivarId: None:
            newUnivarId = newTyvarId @state
            Hash.insert @state.univarsById newUnivarId { originalId = originalUnivarId, constraints = []}
            replaceUnivar originalUnivarId newUnivarId

        >> Dict.for instance.freeTyvars originalTyvarId: tyvar:

            generalizedTyvarId =
                newTyvarId @state

            # The new tyvar has the same typeclasses as the original!
            Hash.insert @state.tyvarsById generalizedTyvarId tyvar

            generalizedTyvarId
            >> TA.TypeVar
            >> applySubstitutionToType originalTyvarId

```








l'indentazione fa la differenza solo
    - dentro ai blocchi
    - dentro try..as
    - binops?


    a =
        b
        c


    a =
        b
     c


    # come interpreto questo?
    a =
  b
    c
    # opzione a) "hey, c'e' un problema"
    #         -------> questo pero' posso parsarlo come "Result ParseError Block" cosi' non si interrompe!!!!
    # opzione b) raddrizza tutto, che fa dei danni orribili se formatto automaticamente



    # e questo?
    value
    >> List.map x: blah
    >> sblorp




    List.map fn x:
        |> meh


    List.map (\x -> x |> meh)



expr/block & pattern
--------------------
.    "textLiteral"  -> LiteralText

.   1111            -> LiteralNumber

.   (
      block or pattern?
      )

    -> Expression

.   [
      commaSeparated
        ?
          ...
        block
      ]

    -> List

.   {
      ?
        ? self
        with
      commaSeparated
        lowerName
        ?
          as
          Type
        ?
          =
          block
        }

    -> Record

.   unop
        self

    -> Unop

.   fn
        pattern
        *
          comma
          pattern
        colon
        block

    -> Fn

.   UpperName

    -> Constructor
    -> Module reference

.   lowerName
        ?
          as
          Type

    -> variableName (immutable or unique)
    -> Record shorthand

.   if
        self
        then
        block
        else
        block

.   try
        self
        as
        +
          pattern
          colon
          block

.   self
        binop
        self


    -> Binop



block
-----
.   expr
.   indented statements








NOTE
----

* Constructor definitions should use `,` between arguments?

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

