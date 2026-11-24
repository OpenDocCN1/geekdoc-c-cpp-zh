local define and then written at the end to make it the returned value of make-double. Note that x is not a parameter to make-double itself but to the function created by make-double.

We can use make-double to get both the square function and the double function (a function that doubles its numerical value):

```
(define square (make-double *))
(define double (make-double +))
```

The symbols "**" and "+-" are the names for the multiplication and addition functions. Their values—which are function values—are passed to the make-double procedure, which in turn returns function values that are assigned to the names square and double. Note that we are using here the simple form of the define, which just assigns computed values rather than defining a function with a given body.

Just as

```
(define a 2)
```

assigns the value 2 to the name a, the expression

```
(define square (make-double *))
```

assigns the function value returned by make-double to the name square.

As noted at the end of Section 3.2, this ability of functional languages, including Scheme, to return function values from higher-order functions means that the runtime environment of functional languages is more complicated than the stack-based environment of a standard block-structured imperative language. Returning the memory used by functions to free storage requires the use of automatic memory management techniques, such as garbage collection, which are discussed in Section 10.5.

# 3.2.7 Static (Lexical) Scoping

Early dialects of Lisp were dynamically scoped, whereas more modern dialects, such as Scheme and Common Lisp, are statically scoped. The term static scope, or lexical scope, refers to the area of a program text in which a declaration of a variable is visible. Thus, in static scoping, the meaning or value of a given variable can be determined just by reading the text of the program. In a dynamically scoped language, by contrast, the meaning of a variable depends on the runtime context.

The concept of scope is important in block-structured languages, where it is possible to nest the declarations of variables. Consider, for example, the following Scheme code segment, which nests a let within a let:

```
> (let ((a 2) (b 3))
   (let ((a (+ a b)))
     (+ a b)))
8
```

The scope rule states that the scope of a variable extends to the end of the block in which it is declared, including any nested blocks, unless that variable is redeclared within a nested block. Thus, in this example, the value of the first instance of (+ a b) is 5, whereas the value of the second instance of (+ a b) is 8.