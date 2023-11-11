* Add keyword to get representation of type and of value: `introspect_type`, `introspect_value`?


BLOCKS
------

Blocks:

let..ins must be closed by a `return` statement.

```
risultato =
     unaFunzione unArgomento (
           x = 3
           y = 4
           return x + y
          )
          unAltroArgomento
```

So that stuff like:

```
         funz =
     fn x:
         y = x + x
 return y
```

Is unambiguous and independent from indentation.

Will need a terminator also for try..as.

And we need a dedicated parser for SPON?


-----> Problems

```
a b
  c d
```

has different meaning from

```
a b
c d
```

How to distinguish them?









NOTE
----
* Error positions span from the start of a block and continue till the start of the next block rather than stopping before the newlines!

* Add test for triple quotes containing quotes

* Add tests for Text functions

* Add test: variable names and attr names cannot contain `/`


