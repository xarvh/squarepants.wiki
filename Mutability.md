To keep the code maintainable and reliable, there are three rules about mutability:

- You can't declare global mutables
- Mutable values can't contain functions
- If a block of code declares a mutable, then the block itself can't return a function

Examples:

```
someValue =
    # This will produce an error, because the type of a mutable can't be a function
    @aMutable = fn x: x

    # This will produce an error, because we have declared a mutable above, so the block can't return functions
    fn y: y
```

Unlike with NonFunction, type variables that might contain functions are acceptable, the important part is that the block *does not know* that it could be a function:

```
findBest goodness list =
   as (a -> Int) -> [a] -> Maybe a

   @best =
       # even if `a` is potentially a function, @best is still a valid mutable
       as Maybe a
       Nothing

   List.for list fn item =
      if goodness item > goodness best: @best := item

   best
```

(Note: I don't have a mathematical proof that these rules are sufficient to prevent mutable state from bleeding out of the block, they may very well be insufficient.)




Why?
----

Mutability is used to
- Get better performance when crunching numbers
- Make the code less abstract and more immediately understandable
- Express efficient shaders

The problem with mutability is that it creates code that's difficult to read and reason about, so the idea is to keep a function that uses mutability in its implementation still "pure" from the outside.

To achieve this, it is very important that mutables exist only within the closure that defines them: once the closure returns, the mutable is no longer reachable in any way.
