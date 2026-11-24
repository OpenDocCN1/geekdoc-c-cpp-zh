To obtain the behavior of the built-in fold_left, we need to assume that the function f is also curried:

```
# let rec fold_left f i l =
  match l with
  | [] -> i
  | h :: t -> fold_left f (f i h) t;;
val fold_left : ('a -> 'b -> 'a) -> 'a -> 'b list -> 'a = <fun>
# fold_left curried_plus 0 [1;2;3;4;5];;
- : int = 15
```

Note again the difference in the inferred type of the functions.

It is of course possible to define fold_left by nesting occurrences of the explicit fun notation within the function's body. The shorthand notation, with juxtaposed arguments, however, is substantially more intuitive and convenient. Note also that OCaml's syntax for function calls—juxtaposition of function and argument—makes the use of a curried function more intuitive and convenient than it is in Scheme:

```
fold_left (+) 0 [1; 2; 3; 4; 5];;    (* OCaml *)
(((curried-fold +) 0) '(1 2 3 4 5))  ; Scheme
```

EXAMPLE 11.75
Currying in OCaml vs Scheme

# 11.7 Theoretical Foundations

EXAMPLE 11.76
Declarative (nonconstructive) function definition

Mathematically, a function is a single-valued mapping: it associates every element in one set (the domain) with (at most) one element in another set (the range). In conventional notation, we indicate the domain and range of, say, the square root function by writing

sqrt : R -> R

We can also define functions using conventional set notation:

sqrt ≡ {(x, y) ∈ R × R | y > 0 ∧ x = y^2}

Unfortunately, this notation is nonconstructive: it doesn't tell us how to compute square roots. Church designed the lambda calculus to address this limitation.

IN MORE DEPTH

Lambda calculus is a constructive notation for function definitions. We consider it in more detail on the companion site. Any computable function can be written as