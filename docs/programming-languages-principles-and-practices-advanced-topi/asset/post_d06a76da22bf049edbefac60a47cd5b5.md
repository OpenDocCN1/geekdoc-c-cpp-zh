
Once a function has been declared it can be called as follows:

```
> fact 5;
val it = 120 : int
```

ML responds with the returned value and its type (it is the name of the current expression under evaluation). ML has essentially the same evaluation rule as Scheme: fact must evaluate to a function, then 5 is evaluated, and its type must agree with the parameter type of the function. The function is then called and its returned value printed together with its type. ML, however, does not need a quote function as in Scheme to prevent evaluation, because data are distinct from programs. In ML, parentheses are almost completely unnecessary, because the system can determine the meaning of items based solely on their position.

One can also define values in ML by using the val keyword:

```
> val Pi = 3.14159;
val Pi = 3.14159 : real
```

In ML, arithmetic operators are written as infix operators as they are in C or Ada. This differs from the uniform prefix notation of Lisp. As a result, operator precedence and associativity are an issue in ML. Of course, ML adheres to the standard mathematical conventions for the usual arithmetic operators. For example, 2 + 3 * 4 means 2 + (3 * 4). In ML, it is also possible to turn infix operators into prefix operators using the op keyword, so that 2 + 3 * 4 can be written as:

```
> op + (2, op * (3,4));
val it = 14 : int
```

Note here that the binary arithmetic operators take pairs of integers as their arguments. These pairs are elements of the Cartesian product type, or tuple type int * int:

```
> (2,3);
val it = (2,3) : int * int
> op *;
val it = fn : int * int -> int
```

Lists are an important feature of ML, as they are in almost every functional language. However, they are not as universal as they are in Lisp, because in ML programs are not themselves lists. A list in ML is indicated by square brackets, with elements separated by commas. For example, a list of the integers 1, 2, and 3 is represented as [1, 2, 3]:

```
> [1,2,3];
val it = [1,2,3] : int list
```

On the other hand, the unary minus or negation operator, which is usually written in mathematics with the same - symbol as subtraction, is written using a tilde in ML. ~5 is negative 5

ML determines the type of this list to be int list. ML's strong typing dictates that lists may only contain elements that all have the same type. Here is an example structure that violates this restriction by mixing types of elements in a list:

```
> [1,2,3.1];
Error: operator and operand don't agree [literal]
operator domain: int * int list
operand: int * real list
in expression:
2 :: 3.1 :: nil
```

If we want to mix data of different types, we must use a tuple:

```
> (1,2,3.1);
val it = (1,2,3.1) : int * int * real
```

The error message generated in the earlier example also gives us a hint as to how ML constructs lists, which is similar to the way Scheme constructs lists. That is, the operator :: corresponds to cons in Scheme, and constructs a list out of an element (which becomes the head of the list) and a previously constructed list (which becomes the tail of the list). For example:

```
> op :: ;
val it = fn : 'a * 'a list -> 'a list
> 2 :: [3,4];
val it = [2,3,4] : int list
```

Note that the type of the :: operator contains a type variable 'a, because :: can be applied to a list containing values of any type. Thus, :: is a function from any type 'a and any list of the same type 'a to a list of the same type 'a.

In ML, every list is constructed by a series of applications of the :: operator:

```
> 1 :: 2 :: 3 :: [];
val it = [1,2,3] : int list
```

Here [] is the empty list, which can also be written as the keyword nil.

ML has operations corresponding to Scheme's car and cdr operators as well, except that they are called hd and tl (for head and tail). For example:

```
> hd [1,2,3];
val it = 1 : int
> tl [1,2,3];
val it = [2,3] : int list
```

In fact, these functions are used much less in ML than their equivalents in Scheme, because ML's pattern-matching ability makes them unnecessary. In ML, if we want to identify the head and tail of a list L, we simply need to write h::t for the list. ML will then extract h as the head and t as the tail by matching the pattern against the list L. If L is empty, the pattern will not match, and the following warning will be generated:

```
> val h::t = [1,2,3];
Warning: binding not exhaustive
    h :: t :: ...
val h = 1 : int
val t = [2,3] : int list
```

Pattern matching is more typically used in function definitions and in case expressions. For example, a list append function in ML can be defined as follows:³

```
> fun append ([], L) = L
  | append (h :: t, L) = h :: append (t, L);
val append = fn : 'a list * 'a list -> 'a list
```

This is equivalent to the following definition using a case expression:

```
> fun append (x,y) =
  case x of
    [] => y
  | (h::t) => h :: append (t,y);
```

Pattern matching can be used in virtually all function definitions where a case analysis is called for, and it can eliminate most uses of if expressions. For example, the recursive factorial function defined previously can also be written using pattern matching:

```
fun fact 0 = 1 | fact n = n * fact (n - 1);
```

Here the second pattern—the variable n—matches anything, but its position as the second pattern implies that it must not be zero; if it were, the first pattern (the integer literal 0) would have matched.

Patterns in ML can also contain wildcards, written as the underscore character. Wildcards are patterns that match anything, but whose contents we don't care about. For example, we could define our own version of the hd function as follows:

```
fun hd (h:_) = h;
```

In fact, this definition will generate a warning message (“match nonexhaustive”), since we have not included a definition of what hd is to do in the case of the empty list. A better definition is the following, which is essentially exactly what the predefined hd does:

```
fun hd (h:_) = h | hd [] = raise Empty;
```

ML's strong typing, while secure and flexible, does impose important constraints on what is an acceptable program. A typical example is a square function, which we define here for real (floating point) values:

```
> fun square x: real = x * x;
val square = fn : real -> real
```

An error will now be generated if we try to call this function with an integer, since ML (like ADA) will not automatically convert an integer into a real:

```
> square 2;
Error: operator and operand don't agree [literal]
operator domain: real
operand:         int
in expression:
square 2
```

Instead, we need to manually convert the integer using a conversion function. In the following example, the function has the same name as the data type we are converting to:

```
> square (real 2);
val it = 4.0 : real
```

We might think that we could define a similar function with the same name for integers:

```
> fun square x: int = x * x;
val square = fn : int -> int
```

but ML does not allow overloading. Thus, this definition will just replace the previous one. We might also try defining a generic version of square by not specifying the type of the parameter:

```
> fun square x = x * x;
val square = fn : int -> int
```

In this case, however, ML simply assumes that we mean x to be an integer. The problem is that, while the built-in arithmetic functions are overloaded for arithmetic types like int and real, we cannot make use of that fact to define any overloaded user-defined functions. For the most part, this is not a problem in the language Haskell (as explained later in this chapter).

A related issue is that certain values in ML do not contain enough type information for ML to properly type check an expression before it is evaluated. The main example of this is the empty list [], which has type 'a list. If ML is to evaluate a polymorphic function on the empty list, ML will, in certain cases, indicate that not enough information is known about the type of []:

```
> rev [];
type vars not generalized because of value
restriction are instantiated to dummy types (X1,X2,...)
val it = [] : ?.X1 list
```

*Older versions of ML made this function definition into an error.
