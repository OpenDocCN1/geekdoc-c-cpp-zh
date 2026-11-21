
```
- val x = [#"c"];
val x = [#"c"] : char list
- val y = [#"b", #"c"];
val y = [#"b", #"c"] : char list
- val z = [#"a", y];
val z = [#"a", [#"b", #"c"]] : char list
```

At first glance, it may seem that the @ operator would be a lot more useful than the cons operator. In fact, the cons operator is used far more often. This is for two reasons. First, it can be used naturally in recursive functions that construct lists one element at a time. Second, it is more efficient (as will be shown in Chapter 21). There are quite a few languages that provide an operator like :: to construct lists. Such an operator was first introduced in the Lisp language, where it was called cons (an abbreviation for construct). That name has become generic, and now any operator like ML's :: is called a cons operator.³

Unlike most operators in ML, the cons operator is right-associative. This turns out to be the most natural associativity for this operation. For example, you would expect 1 :: 2 :: 3 :: [1] to evaluate to the list [1, 2, 3], and it does. If :: were left-associative, 1 :: 2 :: 3 :: [1] would be an error, since the leftmost pair 1 :: 2 does not even have a list as its second operand.

The two important functions for extracting parts of a list are hd and tl (which are abbreviations for head and tail).

```
- val z = 1 :: 2 :: 3 :: [] ;
val z = [1,2,3] : int list
- hd z;
val it = 1 : int
- tl z;
val it = [2,3] : int list
- tl (tl z);
val it = [3] : int list
- tl (tl (tl z));
val it = [] : int list
```

As you can see, the hd function returns the first element of the list, and the tl function returns the rest of the list after the first element. It is an error to try to compute the hd or tl of an empty list.

Although a string in ML is not the same as a list of characters, they obviously have a lot in common. The explode function converts a value of type string into a char list, and the implode function does the opposite conversion.

3. With continued exposure, many people find themselves using the word cons as a verb—to cons something onto a list means to attach it at the front and to cons up a list means to build the list by consing things onto it one at a time.

## 5.10 Function Definitions

Up to this point the ML language system has looked like a calculator; you type things and it evaluates them. The next piece of ML is the first step toward making it less like a calculator and more like a programming language. To define new functions in ML you give a fun definition, like this:

```
fun firstChar s = hd (explode s);
val firstChar = fn : string -> char
- firstChar "abc";
val it = #"a" : char
```

This function, firstChar, takes a string parameter and returns its first character. The syntax of the fun definition is quite simple:

```
<fun-def> ::= fun <function-name> <parameter> = <expression> ;
```

The <function-name> is the name of the function being defined. It can be any legal ML name. The simplest <parameter> is just a variable name, as in the firstChar example. The <expression> is any ML expression. The value of the <expression> is the value the function returns. (This is a subset of the legal syntax for function definitions in ML. Chapter 7 discusses this further.)

Notice that ML figured out the type of firstChar without having to be told, just as it has done all along for expressions. That type, string -> char, describes functions that take a string parameter and return a char result. ML knows that the parameter s must be a string because the explode function was applied to it, and it knows that the result must be a character because that is what hd returns when applied to a list of characters.

The -> symbol is another type constructor, like * and list. Given any two types a and b, a -> b is the type for functions that take a parameter of type a (the domain type) and return a result of type b (the range type).

To write a function that takes more than one input value, you can use a tuple parameter. For example, here is a function that returns the integer quotient of two integer values:

```
- fun quot(a, b) = a div b;
val quot = fn : int * int -> int
- quot (6, 2);
val it = 3 : int
```

It looks like the same kind of parameter list found in many other languages, but remember that ML handles tuple values in a much more general way. Consider this example:

```
- val pair = (6, 2);
val pair = (6,2) : int * int
- quot pair;
val it = 3 : int
```

Here we have defined the variable pair to be the tuple (6, 2), then called our function quot passing that tuple. This shows that there is nothing special about parameter lists on a function call. They are just tuples. Every ML function takes exactly one parameter—the parameter may be a tuple, but whether you build the tuple when you call the function, as in quot (6, 2), or whether you pass a tuple you have already constructed, as in quot pair, makes no difference to ML.

You have already seen enough ML to get a lot of work done with functions. Here, for example, is a function to compute the factorial of a non-negative integer:

```
- fun fact n =
= if n = 0 then 1
= else n * fact(n - 1);
val fact = fn : int -> int
- fact 5;
val it = 120 : int
```

Notice that the definition is spread out over more than one line. Like most modern languages, ML does not care where line breaks occur. They are there only to make the function definition more readable. We could have put the whole thing on one line.

The previous example was a recursive function definition. The fact function has a base case (if n = 0 then 1) that says what value to return for the smallest legal input. It has a recursive case (else n * fact (n - 1)) in which the function calls itself, but with a value that is closer to the base case. Recursion is used much more heavily in ML and the other functional languages than in most imperative languages. Imperative languages make heavy use of iteration: while loops, for loops, and the like. Functional languages make heavy use of recursion. It is possible to write iterative functions in ML, but it is rarely done. We will not use ML's iterative constructs at all in this book.

This next function adds up all the elements of a list:

```
- fun listsum x =
= if null x then 0
= else hd x + listsum(tl x);
val listsum = fn : int list -> int
- listsum [1, 2, 3, 4, 5];
val it = 15 : int
```

The listsum function definition illustrates a common pattern for recursive functions in ML. The base case applies when the list is nil, and the recursive call passes the tl of the list. In this way, listsum is called with x, then recursively with tl x, then with tl (tl x), and so on all the way down to nil. That gives listsum a chance to look at each element of the list (using hd x). This is a pattern to consider whenever you are writing a function that has to do something for each element of a list.

A useful predefined function in ML is the length function, which computes the length of a list. This next example shows an implementation of it:

```
- fun length x =
= if null x then 0
= else 1 + length (tl x);
val length = fn : 'a list -> int
- length [true, false, true];
- length [4.0, 3.0, 2.0, 1.0];
val it = 4 : int
```

An interesting thing about this function definition is the type ML decided for it: 'a list -> int. As has already been shown, 'a is a type variable. The input to length is a list of elements of unknown type. This is an example of a polymorphic function—it allows parameters of different types. We will not have to write a specialized length-computing function for every type of list, one for lists of booleans, another for lists of reals, and so on. This one length function will work on all types of lists. ML functions often end up being polymorphic. There is no special trick to making them that way. This example did not need to use any special syntax. ML just found the type in the usual way.

Now we can answer a question brought up in the previous section: why you should use the test null x instead of x = []. Look at what happens if length is defined using the test x = [] :

```
- fun badlength x =
= if x = [] then 0
= else 1 + badlength (tl x);
val badlength = fn : 'a list -> int
- badlength [true, false, true];
```
