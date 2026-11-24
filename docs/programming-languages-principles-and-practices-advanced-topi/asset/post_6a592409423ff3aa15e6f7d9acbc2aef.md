
For example, consider the lambda expression ((λx. x x) (λx. x x)). Beta-reduction on this expression results in the same expression all over again. Thus, beta-reduction goes into an “infinite loop,” attempting to reduce this expression. If we use this expression as a parameter to a constant expression, as in:

```
((λy. 2) ((λx. x) (λx. x)))
```

then using applicative order, we get an undefined result, while using normal order we get the value 2, since it does not depend on the value of the parameter y.

Functions that can return a value even when parameters are undefined are said to be nonstrict, while functions that are always undefined when a parameter is undefined are strict. In lambda calculus notation, the symbol ⊥ (pronounced “bottom”) represents an undefined value, and a function f is strict if it is always true that f(⊥) = ⊥. Thus, applicative order evaluation is strict, while normal order evaluation is nonstrict.

Normal order reduction is significant in lambda calculus in that many expressions can be reduced, using normal order, to a unique normal form that cannot be reduced further. This is a consequence of the famous Church–Rosser theorem, which states that reduction sequences are essentially independent of the order in which they are performed. The equivalence of two expressions can then be determined by reducing them using normal order and comparing their normal forms, if they exist. This has practical applications for translators of functional languages, too, since a translator can use normal forms to replace one function by an equivalent but more efficient function.

Finally, in this brief overview of lambda calculus, we wish to show how lambda calculus can model recursive function definitions in exactly the way we have treated them in the previous section. Consider the following definition of the factorial function:

```
fact = (λn. (if (= n 0) 1 (* n (fact (- n 1)))))
```

We remove the recursion by creating a new lambda abstraction as follows:

```
fact = (λF. λn. (if (= n 0) 1 (* n (F (- n 1)))) fact
```

In other words, the right-hand side can be viewed as a lambda abstraction, which, when applied to fact, gives fact back again.

If we write this abstraction as

```
H = (λF. λn. (if (= n 0) 1 (* n (F (- n 1)))))
```

then the equation becomes

```
fact = H fact
```

or that fact is a fixed point of H. We could construct a least-fixed-point solution by building up a set representation for the function. However, in the lambda calculus, lambda expressions are primitive; that is, we cannot use sets to model them. Thus, to define a recursive function fact in the lambda calculus, we need a function Y for constructing a fixed point of the lambda expression H. Y needs, therefore, to have the property that Y = H fact or Y = H (Y H). Such a Y can indeed be defined by the following lambda expression:

```
Y = (λh. (λx. h (x x)) (λx. h (x x))).
```

Y is called a fixed-point combinator, a combinator being any lambda expression that contains only bound variables. Such a Y actually constructs a solution that is in some sense the “smallest.” Thus, one can refer to the least-fixed-point semantics of recursive functions in lambda calculus, as well as in the ordinary set-based theory of functions.

## Exercises

- 3.1 The following C function computes the power a^b, where a is a floating-point number and b is a (non-negative) integer:

```
double power(double a, int b){
    int i;
    double temp = 1.0;
    for (i = 1; i <= b; i++) temp *= a;
    return temp;
}
```

- (a) Rewrite this procedure in functional form.
- (b) Rewrite your answer to (a) using an accumulating parameter to make it tail recursive.

- 3.2 A function that returns the maximum value of a 0-ended list of integers input from a user is given by the following C function:

```
int readMax(){
    int max, x;
    scanf("%d",&x);
    if (x != 0){
        max = x;
        while (x != 0){
            scanf("%d",&x);
            if (x > max) max = x;
        }
        return max;
    }
}
```

Rewrite this procedure as much as possible in functional style using tail recursion (the scanf procedure prevents a complete removal of variables).

- 3.3 Recursive sorts are easier to write in functional style than others. Two recursive sorts are Quicksort and Mergesort. Write functional versions of (a) Quicksort; (b) Mergesort in an imperative language of your choice (e.g., C, Ada, C++, Python), using an array of integers as your basic data structure.

- 3.4 It is possible to write nonrecursive programs that implement recursive algorithms using a stack, but at the cost of extra source code complexity (a necessary overhead of using a nonrecursive language like FORTRAN). Write nonrecursive versions of (a) Quicksort; (b) Mergesort. Discuss the difficulties of the added complexity. (c) Which of the two sorts is easier to implement nonrecursively? Why?

- 3.5 Which of the following functions are referentially transparent? Explain your reasoning.
  - (a) The factorial function
  - (b) A function that returns a number from the keyboard
  - (c) A function p that counts the number of times it is called

- 3.6 Is a function that has no side effects referentially transparent? Explain.

- 3.7 The binomial coefficients are a frequent computational task in computer science. They are defined as follows for n >= 0, 0 <= k <= n (! is factorial and 0! = 1):
B(n, k) = n! / ((n - k)! k!)
  - (a) Write a procedure using a loop to compute B(n, k). Test your program on B(10, 5).
  - (b) Use the following recurrence and the fact that B(n, 0) = 1 and B(n, n) = 1 to write a functional procedure to compute B(n, k):
B(n, k) = B(n - 1, k - 1) + B(n - 1, k)
Test your program on B(10, 5).
  - (c) Can you write a more efficient program than your program of (b) and still preserve the functional style? (Hint: Think of pass by need memoization as discussed in Section 3.5.)

- 3.8 Complete the following functional programming exercises using Scheme, ML, or Haskell:
  - (a) Write a tail-recursive function to compute the length of an arbitrary list.
  - (b) Write a function that computes the maximum and minimum of a list of integers.
  - (c) Write a function that collects integers from the user until a 0 is encountered and returns them in a list in the order they were input (Scheme or ML only).
  - (d) Use the functions you wrote for exercises (b) and (c) to write a program to input a 0-ended list of integers, print the list in the order entered, and print the maximum and minimum of the list. For this exercise, use only Scheme or ML.
  - (e) Write Quicksort for a list of integers (Scheme or ML only).
  - (f) Write Mergesort for a list of integers.
  - (g) A Pythagorean triple is a tuple of integers (x, y, z) such that x * x + y * y == z * z. Write a function with a parameter n to print all Pythagorean triples such that 1 <= x <= y <= z <= n.
  - (h) Write a higher-order function twice that takes as a parameter a function of one argument and returns a function that represents the application of that function to its argument twice. Given the usual definition of the square function, what function is (twice (twice square))?
  - (i) Write a higher-order function `inc_n` that takes an integer n as a parameter and returns an nth increment function, which increments its parameter by n. Thus, in Scheme syntax, `((inc_n 3) 2) = 5` and `((inc_n -2) 3) = 1`.

- 3.9 Suppose that you want to use a list data structure to implement a Set data type. Write insert and member operations in (a) Scheme; (b) ML; (c) Haskell. Make sure that in ML and Haskell your Set data type is distinct from a list. (d) In Haskell, define your Set type to be an instance of classes Eq and Show.

- 3.10 Given the definition of a binary search tree in Haskell as given in the text:
```
data BST a = Nil | Node (BST a) (BST a)
```
write a show function (show:: (BST a) -> String) as it would be generated by a Haskell deriving. Show clause.

- 3.11 Many functions discussed in this chapter are not completely tail recursive, but are almost tail recursive. In these functions, the recursive call comes just before an arithmetic operation, which is the last operation in the function. For example, factorial and length of a list are almost tail recursive in this sense. Describe a general pattern for turning an almost tail-recursive function into a loop, in the same way that a tail-recursive function can be so transformed, as described in Section 3.1. Can a translator recognize almost tail recursion as easily as tail recursion? How might it do so?

- 3.12 Draw box and pointer diagrams for the following Scheme lists:
  - `((car)))`
  - `(1 (2 (3 4)) (5))`
  - `(a ( ) ) ((c) (d) b) e)`

- 3.13 Use the box and pointer diagrams of the last exercise to compute the following for each Scheme list for which they make sense:

```
(car (car L))
(car (cdr L))
(car (cdr (cdr (cdr L))))
(cdr (car (cdr (cdr L))))
```

- 3.14 Represent the following elements as car/cdr expressions of the lists of Exercise 3.12:
of the first list
of the second list
of the third list

- 3.15 Scheme's basic data structure is actually a little more general than the lists described in this chapter. Indeed, since the car of a list can be a list or an atom, it is also possible for the cdr to be an atom as well as a list. In the case when the cdr is not a list, the resulting structure is called a pair or S-expression instead of a list and is written (a . b), where a is the car and b is the cdr. Thus, (cons 2 3) = (2 . 3), and (cdr '(2 . 3)) = 3. The list (2 3 4) can then be written in pair notation as (2 . (3 . (4 . ()))). Discuss any advantages you can think of to this more general data structure.
