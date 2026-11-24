Function expressions can be used to create function return values as well as function arguments, as, for example, a make_double function that repeats an argument to a two-parameter function:

```
> fun make_double f = fn x => f (x,x);
val make_double = fn : (’a * ’a -> ’b) -> ’a -> ’b
> val square = make_double (op * );
val square = fn : int -> int
> val double = make_double (op +);
val double = fn : int -> int
> square 3;
val it = 9 : int
> double 3;
val it = 6 : int
```

ML has a number of built-in higher-order functions, including function composition, given by the letter o (lowercase letter "O"). For example:

```
> val double_square = double o square;
val double_square = fn : int -> int
> double_square 3;
val it = 18 : int
```

Higher-order functions and expressions whose values are functions are made even more useful in ML through a process known as currying. A function of multiple parameters that can be viewed as a higher-order function of a single parameter that returns a function of the remaining parameters is said to be curried, after the logician Haskell B. Curry. For example, the following definition of a map function is curried, because the parameters can be supplied separately (13) (or together):

```
> fun map f [] = [] | map f (h::t) = (f h):: map f t;
val map = fn : (’a -> ’b) -> ’a list -> ’b list
> val square_list = map square;
val square_list = fn : int list -> int list
> square_list [1,2,3];
val it = [1,4,9] : int list
> map (fn x => x + x) [1,2,3];
val it = [2,4,6] : int list
```

The map function as defined here is in fact predefined in ML.