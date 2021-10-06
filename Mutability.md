To keep the code maintainable and reliable, there are three rules about mutability:

- You can't declare global mutables.
- If a block of code declares a mutable, then the block itself can't return a function
- Mutable values can't contain functions

Unlike with NonFunction, type variables that might contain functions are acceptable, the important part is that the block *does not know* that it could be a function. =)

(Note: I don't have a mathematical proof that these rules are sufficient to prevent mutable state from bleeding out of the block, they may very well be insufficient.)




Why?
----

Mutability is used to
- Get better performance when crunching numbers
- Make the code less abstract and more immediately understandable
- Express efficient shaders

The problem with mutability is that it creates code that's difficult to read and reason about, so the idea is to keep a function that uses mutability in its implementation still "pure" from the outside.

To achieve this, it is very important that mutables exist only within the closure that defines them: once the closure returns, the mutable is no longer reachable in any way.
