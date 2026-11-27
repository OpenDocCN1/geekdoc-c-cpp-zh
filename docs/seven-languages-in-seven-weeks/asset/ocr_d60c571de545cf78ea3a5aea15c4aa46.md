can see what Haskell's type inference is doing. You can use :t, or you can turn on the :t option that does something similar, like this:

```
Prelude> :set +t
Prelude> 5
5
it :: Integer
Prelude> 5.0
5.0
it :: Double
Prelude> "hello"
"hello"
it :: [Char]
Prelude> (5 == (2 + 3))
True
it :: Bool
```

Now, after every expression, you can see the type that each expression returns. Let me warn you that using :t with numbers is confusing. That has to do with the interplay between numbers and the console. Try to use the :t function:

```
Prelude> :t 5
5 :: (Num t) => t
```

That is not the same as the type we got before, it :: Integer. The console will try to treat numbers as generically as possible, unless you have done a :set. Rather than a pure type, you get a class, which is a description of a bunch of similar types. We'll learn more in Classes, on page 291.

# Functions

The centerpiece of the whole Haskell programming paradigm is the function. Since Haskell has strong, static typing, you'll specify each function in two parts: an optional type specification and the implementation. We're going to go quickly through concepts you've seen in other languages, so hang on tight.

# Defining Basic Functions

A Haskell function traditionally has two parts: the type declaration and the function declaration.

Initially, we're going to be defining functions within the console. We'll use the let function to bind values to implementations. Before defining a function, try let. As with Lisp, in Haskell, let binds a variable to a function in a local scope.