is particularly elegant. In order to ensure that procedure functions can be composed as their mathematical counterparts, one must avoid the so-called side effects. To understand what we mean by side effects, consider the following code:

```
var flag = true // a switch: can be either true or false
def f(n : Int) = {
  var k = 0 // local variable
  if (flag) k=n else k=2*n
  flag = ! flag // destructive assignment!
  k // what the function yields
}
println(f(1) + f(2))
println(f(2) + f(1))
```

This code will print the numbers 5 and 4 on the computer screen. If f was a pure function, then the two commands would print exactly the same. The problem with this code is the destructive assignment, that is, a command that modifies the value of a variable. Programming languages that allow the use of such assignments are called referentially opaque. On the other hand, languages that do not permit the use of destructive assignments are called referentially transparent. In general, languages that are referentially transparent are purely functional languages like Haskell [38] and Erlang [5]. Obviously, one can keep side effects out of the programs in a referentially opaque language by deliberately avoiding the use of destructive assignments. Nevertheless, functional programming languages provide a number of tools. For example, pattern matching, algebraic types, that is, the disjoint union of several types) that greatly facilitate programming in these languages. But these are not the fundamental differences between an imperative language (i.e., nonfunctional for our purposes) and a functional programming language. The fundamental difference lies in the way solutions to problems are expressed. Typically, an imperative program is a sequence of “imperatives which describe how the computer must solve a problem in terms of state changes (updates to assignable variables)” while “a functional program describes what is to be computed, that is the program is just an expression, defined in terms of the pre-defined and user-defined functions, the value of which constitutes the result of the program” [21].

# 1.3 Extendable languages

In October 1998, at the ACM Conference on Object-Oriented Programming, Systems, Languages, and Applications, Guy L. Steele Jr. advocated that “[A] language