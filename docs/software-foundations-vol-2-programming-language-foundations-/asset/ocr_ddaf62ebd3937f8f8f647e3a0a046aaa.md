```
t ::= x        variable
    | \x:T1.t2 abstraction
    | t1 t2    application
    | tru      constant true
    | fls      constant false
    | test t1 then t2 else t3 conditional
```

The \ symbol in a function abstraction \x:T.t is generally written as a Greek letter "lambda" (hence the name of the calculus). The variable x is called the parameter to the function; the term t is its body. The annotation :T1 specifies the type of arguments that the function can be applied to.

# Some examples:

+   - \x:Bool. x
+     The identity function for booleans.
+   - (\x:Bool. x) tru
+     The identity function for booleans, applied to the boolean tru.
+   - \x:Bool. test x then fls else tru
+     The boolean "not" function.
+   - \x:Bool. tru
+     The constant function that takes every (boolean) argument to tru.
+   - \x:Bool. \y:Bool. x
+     A two-argument function that takes two booleans and returns the first one. (As in Coq, a two-argument function is really a one-argument function whose body is also a one-argument function.)
+   - (\x:Bool. \y:Bool. x) fls tru
+     A two-argument function that takes two booleans and returns the first one, applied to the booleans fls and tru.
+     As in Coq, application associates to the left — i.e., this expression is parsed as ((\x:Bool. \y:Bool. x) fls) tru.
+   - \f:Bool->Bool. f (f tru)
+     A higher-order function that takes a function f (from booleans to booleans) as an argument, applies f to tru, and applies f again to the result.
+   - (\f:Bool->Bool. f (f tru)) (\x:Bool. fls)
+     The same higher-order function, applied to the constantly fls function.

As the last several examples show, the STLC is a language of higher-order functions: we can write down functions that take other functions as arguments and/or return other functions as results.