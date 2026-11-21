
Here g was used to create a function called add2 that knows how to add 2 to any parameter. In effect, add2 is a specialized version of g, with the first parameter fixed at 2 but the second parameter still open.

For a more practical example, imagine defining the quicksort function as a curried function that takes the comparison function first and the list to sort second. So it would have this type:

```
('a * 'a -> bool) -> 'a list -> 'a list
```

We could use this curried quicksort in the usual way, giving all of its parameters at once:

```
- quicksort (op <) [1,4,3,2,5];
val it = [1,2,3,4,5] : int list
```

Or we could use it to create specialized sorting functions by giving just the first parameter, like this:

```
- val sortBackward = quicksort (op >);
val sortBackward = fn : int list -> int list
- sortBackward [1,4,3,2,5];
val it = [5,4,3,2,1] : int list
```

As you can see, the curried quicksort is useful in more ways than a quicksort that takes its parameters as a tuple.

Of course, currying could be generalized for any number of parameters. Here is an example that adds three numbers together, first using a tuple and then in curried form:

```
- fun f (a,b,c) = a + b + c;
val f = fn : int * int * int -> int
- fun g a = fn b => fn c => a + b + c;
val g = fn : int -> int -> int -> int
- f (1,2,3);
val it = 6 : int
- g 1 2 3;
val it = 6 : int
```

Once you are sure that you understand how these currying examples work, you can be let in on a little secret: there is a much easier way to write curried functions. For example, these two definitions do exactly the same thing:

```
fun g a = fn b => fn c => a + b + c;
fun g a b c = a + b + c;
```

The second way is much shorter to write but identical in meaning. ML treats it as an abbreviation for the first way. This section started out showing you how to write

## 9.5 Predefined Higher-Order Functions

This section will use three important predefined higher-order functions: map, foldr, and foldl. (As you might guess from the names, foldr and foldl are very similar, with one subtle but important difference.) Once you get comfortable using these functions you will find them very helpful. The exercises at the end of this chapter will give you some idea of the versatility of these functions.

### The map Function

The map function is used to apply some function to every element of a list, collecting a list of the results. For example:

```
- map (fn x => ~x) [1,2,3,4];
val it = [~1,~2,~3,~4] : int list
```

This example applies the negation function, ~, to every element of the list [1,2,3,4]. The result is the original list, with every element negated. Here are some other examples:

```
- map (fn x => x + 1) [1,2,3,4];
- val it = [2,3,4,5] : int list
- map (fn x => x mod 2 = 0) [1,2,3,4];
- val it = [false,true,false,true] : bool list
- map (op +) [(1,2),(3,4),(5,6)];
- val it = [3,7,11] : int list
```

The last example applies the function of the + operator to a list of pairs. The result is a list of the sums formed from each pair.

You can tell from the way map is called that it is a curried function. It takes two parameters, but they are not grouped together as a tuple. Its type is

```
('a -> 'b) -> 'a list -> 'b list
```

If you call it with just the first parameter, you get a function that transforms lists using a fixed function. For example:

```
- val f = map (op +);
val f = fn : int * int list -> int list
- f [(1,2),(3,4)];
val it = [3,7] : int list
```

The most important thing to remember about using map is that the result will always be a list that is the same length as the input list. When you have a problem to solve that involves converting one list into another list of the same length, and when each element of the output list depends only on the corresponding element of the input list, you may be able to use map to solve the problem. If these requirements are not met, you may be able to use foldr or foldl instead.

### The foldr Function

The foldr function is used to combine all the elements of a list into one value. This example adds up all the elements of a list:

```
- foldr (op +) 0 [1,2,3,4];
```

The foldr function takes three parameters: a function f, a starting value c, and a list of values [x1, ..., xn]. It starts with the rightmost element xn and computes f(xn, c). Then it folds in the next element xn-1, computing f(xn-1, f(xn, c)). It continues in this way until all the elements have been combined. The result is

```
f x1 (f x2 ... f xn (f xn c))...)
```

For example, foldr (op +) 0 [1,2,3,4] adds up the list by computing 1+(2+(3+(4+0))). Here is foldr in action:

```
- foldr (op +) 0 [1,2,3,4];
- val it = 10 : int
- foldr (op * ) 1 [1,2,3,4];
- val it = 24 : int
- foldr (op ^) "" ["abc","def","ghi"];
- val it = "abcdefghi" : string
- foldr (op ::) [5] [1,2,3,4];
val it = [1,2,3,4,5] : int list
```

Did you notice the space after the * in the expression (op * )? Writing the expression without extra space would confuse ML, since * ) is used to close ML comments.

You can tell from the way foldr is called that it is a curried function. It takes three parameters, but not grouped together as a tuple. This is its type:

```
('a * 'b -> 'b) -> 'b -> 'a list -> 'b
```

One common way to use foldr is to give it the first two parameters, but not the third. The result is a function that takes a list and folds it with a fixed function and an initial value:

```
- val addup = foldr (op +) 0;
val addup = fn : int list -> int
- addup [1,2,3,4,5];
val it = 15 : int
```

The examples above show foldr being used with operators: op +, op ::, and so forth. In the exercises at the end of the chapter, you will rarely find that there is an operator that performs exactly the function you need. Usually, you have to write a little anonymous function for foldr, so the call will look more like this:

```
foldr (fn (a,b) => function body) c x
```

Here, c is the starting value for the fold—usually a constant—and x is the input list. Some important tips for using foldr:

- On the first call of the anonymous function, a will be the rightmost element from the list x and b will be the starting value c.
- On each subsequent call of the anonymous function, a will be the next element from the list x and b will be the result accumulated so far—that is, the previous value returned by the anonymous function.
- These values all have the same type: b, c, the value returned by the anonymous function, and the value returned by the foldr.
- The type of the elements of the list x is the same as the type of a.
- The starting value c is what foldr will return if the list x is empty.

These tips can help you figure out how to use foldr to solve programming problems. For example, suppose you want to write a function thin that takes an int list and returns the same list, but with all the negative numbers eliminated. You can rule out using map for this, since the result list does not necessarily have the same length as the input list. So you start with the pattern described above:

```
fun thin L = foldr (fn (a,b) => function body) c L;
```

The result is supposed to be an int list, so it follows that b, c, and the value returned by the anonymous function must also be of type int list. Furthermore, if the input list L is the empty list, the output should also be the empty list; so it follows that the starting value c should be []. All that remains is to write the body of the anonymous function. It takes an int a and an int list b, and returns either a::b (if a is to be accumulated in the result) or just b (if a is to be omitted). This is simply

```
fun thin L =
foldr (fn (a,b) => if a < 0 then b else a::b) [] L;
```

### The foldl Function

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

## 9.6 Conclusion

This chapter introduced the following parts of ML:

- The general syntax for a match.
- The case expression (using matches).
- The idea of function values and anonymous functions.
