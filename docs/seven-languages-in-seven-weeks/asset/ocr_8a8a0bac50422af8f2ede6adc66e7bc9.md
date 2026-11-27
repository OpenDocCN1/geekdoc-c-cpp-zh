For the list, we wrap up the function in the list. To unwrap it, our bind calls the function on every element of the list with map and then concatenates the results together. concat and map are applied in sequence often enough that there's a function that does both for convenience, but we could have easily used concat (map f m).

To give you a feel for the list monad in action, take a look at the following script, in do notation:

```
Main> let cartesian (xs,ys) = do x <- xs; y <- ys; return (x,y)
Main> cartesian ([1,2], [3..4])
[(1,3),(1,4),(2,3),(2,4)]
```

We created a simple function with do notation and monads. We took x from a list of xs, and we took y from a list of xy. Then, we returned each combination of x and y. From that point, a password cracker is easy.

```
Download haskell/password.hs
module Main where
crack = do x <- [ 'a'..'c' ] ; y <- [ 'a'..'c' ] ; z <- [ 'a'..'c' ] ;
    let { password = [ x, y, z ] } ;
    if attempt password
    then return (password, True)
    else return (password, False)
attempt pw = if pw == "cab" then True else False
```

Here, we're using the list monad to compute all possible combinations. Notice that in this context, x <- [5t] means "for each x taken from [5t]." We let Haskell do the heavy lifting. At that point, all you need to do is try each password. Our password is hard-coded into the attempt function. There are many computational strategies that we could have used to solve this problem such as list comprehensions, but this problem showed the computational strategy behind list monads.

# Maybe Monad

So far, we've seen the Identity monad and the List monad. With the latter, we learned that monads supported a central computational strategy. In this section, we'll look at the Maybe monad. We'll use this one to handle a common programming problem: some functions might fail. You might think we're talking about the realm of databases and communications, but other far simpler APIs often need to support the idea of failure. Think a string search that returns the index of a string. If the string is present, the return type is an Integer. Otherwise, the type is Nothing.