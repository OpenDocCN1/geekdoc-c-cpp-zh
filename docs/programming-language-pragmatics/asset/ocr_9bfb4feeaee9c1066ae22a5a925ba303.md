```
("term" (("(" "id" "number") ("factor" "factor_tail")))
("term_tail"
 (("+" "-") ("add_op" "term" "term_tail"))
 (("*" "/") "id" "read" "write" ()))
("factor"
 (("(" ")") ("mult_op" "factor" "factor_tail"))
 (("$" "*") "*" "+" "-" "id" "read" "write" ()))
("add_op" (("+") ("*")) (("-") ("-")))
("mult_op" (("*") ("*")) (("/") ("/")))
("factor"
 (("id") ("id"))
 (("number") ("number"))
 (("(" "*" "expr" ")") ")))
```

(Hint: You may want to define a right_context function that takes a nonterminal B as argument and returns a list of all pairs (A, β), where A is a nonterminal and β is a list of symbols, such that for some potentially different list of symbols α, A → α B β. This function is useful for computing FOLLOW sets. You may want to build a tail-recursive function that recomputes FIRST and FOLLOW sets until they converge. You will find it easier if you do not include ε in either set, but rather keep a separate estimate, for each nonterminal, of whether it may generate ε.)

+   11.16 Write an equality operator (call it =/) that works correctly on the yearday type of Example 11.38. (You may need to look up the rules that govern the occurrence of leap years.)

+   11.17 Create addition and subtraction functions for the celsius and fahrenheit temperature types introduced in Sidebar 11.3. To allow the two scales to be mixed, you should also define conversion functions ct_of_ft : fahrenheit_temp -> celsius_temp and ft_of_ct : celsius_temp -> fahrenheit_temp. Your conversions should round to the nearest degree (half degrees round up).

+   11.18 We can use encapsulation within functions to delay evaluation in OCaml:

```
type 'a delayed_list =
  Pair of 'a * 'a delayed_list
| Promise of (unit -> 'a * 'a delayed_list);;
```

```
let head = function
| Pair (h, r) -> h
| Promise (f) -> let (a, b) = f() in a;;
```

```
let rest = function
| Pair (h, r) -> r
| Promise (f) -> let (a, b) = f() in b;;
```

Now given