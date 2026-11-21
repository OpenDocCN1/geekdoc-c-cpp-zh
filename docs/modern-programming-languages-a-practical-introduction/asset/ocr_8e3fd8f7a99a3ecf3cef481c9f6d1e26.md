# The foldl Function

Like foldr, the foldl function is used to combine all the elements of a list into one value. In fact, foldr and foldl sometimes produce the same results:

```
- foldl (op +) 0 [1,2,3,4];
 val it = 10 : int
 - foldl (op *) 1 [1,2,3,4];
 val it = 24 : int
```

All the tips about how to use foldr also apply to foldl, with one subtle difference: foldl starts with the leftmost element in the list and proceeds from left to right.

The foldl function takes the same three parameters as foldr: a function f, a starting value e, and a list of values [x1, ..., xn]. It starts with the leftmost element x1 and computes f(x,e). Then it folds in the next element x2, computing f(x2,f(x,e)). It continues in this way until all the elements have been combined. The result is

```
f(xn,f(xn-1,...f(x2,f(x,e))...))
```

For example, foldl (op +) 0 [1,2,3,4] adds up the list by computing 4+(3+(2+(1+0))). Compare this with the function computed by foldr. The foldr function starts with the rightmost element of the list; the foldl function starts with the leftmost element of the list. For operations that are associative and commutative, like addition and multiplication, this difference is invisible. For other operations, like concatenation, it matters a lot. Compare these foldr and foldl results:

```
- foldr (op ^) "" ["abc","def","ghi"];
 val it = "abcdefghi" : string
 - foldl (op ^) "" ["abc","def","ghi"];
 val it = "ghidefabc" : string
 - foldr (op -) 0 [1,2,3,4];
 val it = -2 : int
 - foldl (op -) 0 [1,2,3,4];
 val it = 2 : int
```

# 9.6 Conclusion

This chapter introduced the following parts of ML:

+   - The general syntax for a match.
+   - The case expression (using matches).
+   - The idea of function values and anonymous functions.