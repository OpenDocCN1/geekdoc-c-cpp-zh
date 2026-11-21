The first one is in the pattern-matching style; the second one accomplishes the same thing without giving alternative patterns. Many ML programmers prefer the pattern-matching style, since it usually gives shorter and more legible functions.

This example, without the pattern-matching style, was used back in Chapter 5:

```
fun fact n =
 if n = 0 then 1
 else n * fact(n - 1);
```

It can be written in the pattern-matching style like this:

```
fun fact 0 = 1
 | fact n = n * fact(n - 1);
```

This is easier to read, since it clearly separates the base case from the recursive case. Here is another earlier example that doesn't use the pattern-matching style:

```
fun reverse L =
 if null L then nil
 else reverse(tl L) @ [hd L];
```

It can be written in the pattern-matching style like this:

```
fun reverse nil = nil
 | reverse (first :: rest) = reverse rest @ [first];
```

This shows another advantage of using pattern matching. By matching the compound pattern (first :: rest), we are able to extract the head and tail of the list without having to explicitly apply the hd and tl functions. That makes the code shorter and easier to read. (It doesn't make it any faster, though. In either case, the ML language system has to find the head and tail of the list.)

Functions that operate on lists often have the same structure as this reverse function: one alternative for the base case (nil) and one alternative for the recursive case (first :: rest), making a recursive call using the tail of the list (rest). Any function that needs to visit all the elements of a list will have a similar recursive structure. Suppose we want to compute the sum of all the elements of a list.

```
fun f nil = 0
 | f (first :: rest) = first + f rest;
```

See how the function definition follows the same structure? It just says that the sum of the elements in an empty list is 0, while the sum in a non-empty list is the first element plus the sum of the rest. Suppose we want to count how many true values are in a list of booleans: