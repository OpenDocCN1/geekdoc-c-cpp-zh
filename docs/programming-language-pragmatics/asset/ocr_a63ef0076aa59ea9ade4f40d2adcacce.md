in the early 1990s). Among the ML family languages, OCaml is known for the efficiency of the INRIA implementation and for its widespread commercial adoption: among other domains, OCaml is popular in the finance industry.

The INRIA OCaml distribution includes both a byte-code compiler (with accompanying virtual machine) and an optimizing native-code compiler for a variety of machine architectures. The interpreter can be used either interactively or to execute a previously written program. The easiest way to learn the language is to experiment with the interpreter interactively. The examples in the remainder of this section all work in that environment.

# EXAMPLE 11.21 Interacting with the interpreter

The interpreter repeatedly reads an expression from standard input, evaluates that expression, and prints the resulting value. If the user types

```
```
3 + 4;;
```
```

the interpreter will print

```
```
- : int = 7
```
```

Double semicolons are used to indicate the end of a “top-level form”—an expression in the outermost scope. The output indicates that the user’s expression (–) was an integer of value 7.

If the user types

```
```
7;;
```
```

the interpreter will also print

```
```
- : int = 7
```
```

(The number 7 is already fully evaluated.) Rather than type preexisting code into the interpreter directly, the programmer can instruct the interpreter to load it from a file:

```
```
#use "mycode.ml";;
```
```

The initial hash sign indicates that this is a directive to the interpreter, rather than an expression to be evaluated.

# EXAMPLE 11.22 Function call syntax

To invoke a function, one types the function name followed by its argument(s):

```
```
cos 0.0;; ==> 1.0
min 3 4;; ==> 3
```
```