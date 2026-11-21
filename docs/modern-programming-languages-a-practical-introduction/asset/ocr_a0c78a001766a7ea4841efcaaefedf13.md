+   - The fn expression for creating anonymous functions (using matches).

+   - The idea of higher-order functions.

+   - The idea of currying.

+   - The long and short forms for writing curried functions.

+   - The predefined, curried, higher-order functions map, foldr, and foldl.

# Exercises

The first 25 exercises should all have one-line solutions using map, foldr, or foldl. You can also use other predefined functions, of course, but do not write any additional named functions and do not use explicit recursion. If you need helper functions, use anonymous ones. For example, if the problem says “write a function add2 that takes an int list and returns the same list with 2 added to every element,” your answer should be

```
fun add2 x = map (fn a => a + 2) x;
```

You have seen some of these problems before. The trick now is to solve them in this new, concise form.

**Exercise 1** Write a function il2rl of type int list -> real list that takes a list of integers and returns a list of the same numbers converted to type real. For example, if you evaluate il2rl [1,2,3] you should get [1.0,2.0,3.0].

**Exercise 2** Write a function ordlist of type char list -> int list that takes a list of characters and returns the list of the integer codes of those characters. For example, if you evaluate ordlist [#"A",#"b",#"C"] you should get [65,98,67].

**Exercise 3** Write a function squarelist of type int list -> int list that takes a list of integers and returns the list of the squares of those integers. For example, if you evaluate squarelist [1,2,3,4] you should get [1,4,9,16].

**Exercise 4** Write a function multpairs of type (int * int) list -> int list that takes a list of pairs of integers and returns a list of the products of each pair. For example, if the input is [(1,2) , (3,4)], your function should return [2,12].