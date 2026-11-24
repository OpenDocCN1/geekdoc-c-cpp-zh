
EXAMPLE 6.72 Iterating with procs in Ruby

Like a lambda expression in Scheme, a square-bracketed block in Smalltalk creates a first-class function, which we then pass as argument to the to: by: do: iterator. The iterator calls the function repeatedly, passing successive values of the index variable i as argument. Iterators in Ruby are also similar, with functional semantics but syntax reminiscent of Python or C#. Our upto iterator in Ruby could be written as follows:

```
def upto(first, last, inc)
    while first <= last do
        yield first
        first += inc
    end
end
...
sum = 0
upto(1, 100, 2) { |i| sum += i }
puts sum
=> 2500
```

This code is defined as syntactic sugar for

```
def upto(first, last, inc, block)
    while first <= last do
        block.call(first)
        first += inc
    end
end
...
sum = 0
upto(1, 100, 2, Proc.new { |i| sum += i })
puts sum
```

When a block, delimited by braces or do...end, follows the parameter list of a function invocation, Ruby passes a closure representing the block (a "proc") as an implicit extra argument to the function. Within the body of the function, yield is defined as a call to the function's last parameter, which must be a proc, and need not be explicitly declared.

For added convenience, all of Ruby's collection objects (arrays, ranges, mappings, and sets) support a method named each that will invoke a block for every element of the collection. To sum the first 100 integers (without the step size of 2), we could say

```
sum = 0
(1..100).each { |i| sum += i }
puts sum
=> 5050
```

This code serves as the definition of conventional for-loop syntax, which is further syntactic sugar:

```
sum = 0
for i in (1..100) do
  sum += i
end
puts sum
```

In Lisp and Scheme, one can define similar syntactic sugar using continuations (Section 6.2.2) and lazy evaluation (Section 6.6.2); we consider this possibility in Exercises 6.34 and 6.35.

### Iterating without iterators

```
EXAMPLE 6.73
Limiting iterators in C

bin_tree *my_tree;
tree_iter ti;
...
for (ti_create(my_tree, &ti); !ti_done(&ti); ti_next(&ti)) {
  bin_tree *n = ti_val(ti);
  ...
}
ti_delete(&ti);
```

There are two principal differences between this code and the more structured alternatives: (1) the syntax of the loop is a good bit less elegant (and arguably more prone to accidental errors), and (2) the code for the iterator is simply a type and some associated functions—C provides no abstraction mechanism to group them together as a module or a class. By providing a standard interface for iterator abstractions, object-oriented languages facilitate the design of higher-order mechanisms that manipulate whole collections: sorting them, merging them, finding their intersection or difference, and so on. We leave the C code for tree_iter and the various ti_ functions to Exercise 6.20.

### 6.5.4 Generators in Icon

Icon generalizes the concept of iterators, providing a generator mechanism that causes any expression in which it is embedded to enumerate multiple values on demand.

> IN MORE DEPTH
>
> We consider Icon generators in more detail on the companion site. The language's enumeration-controlled loop, the every loop, can contain not only a generator, but any expression that *contains* a generator.

Generators can also be used in constructs like `if` statements, which will execute their nested code if *any* generated value makes the condition true, automatically searching through all the possibilities. When generators are nested, Icon explores all possible combinations of generated values, and will even *backtrack* where necessary to undo unsuccessful control-flow branches or assignments.

### 6.5.5 Logically Controlled Loops

In comparison to enumeration-controlled loops, logically controlled loops have many fewer semantic subtleties. The only real question to be answered is where within the body of the loop the terminating condition is tested. By far the most common approach is to test the condition before each iteration. The familiar while loop syntax for this statement was introduced in Algol-W:

EXAMPLE 6.74
while loop in Algol-W

```
while condition do statement
```

To allow the body of the loop to be a statement list, most modern languages use an explicit concluding keyword (e.g., end), or bracket the body with delimiters (e.g., { ... }). A few languages (notably Python) indicate the body with an extra level of indentation.

### Post-test Loops

Occasionally it is handy to be able to test the terminating condition at the bottom of a loop. Pascal introduced special syntax for this case, which was retained in Modula but bypassed in Ada. A *post-test loop* allows us, for example, to write

EXAMPLE 6.75
Post-test loop in Pascal and Modula

```
repeat
    readln(line)
until line[1] = '$';
```

instead of

```
readln(line);
while line[1] <> '$' do
    readln(line);
```

The difference between these constructs is particularly important when the body of the loop is longer. Note that the body of a post-test loop is always executed at least once.

EXAMPLE 6.76
Post-test loop in C

```
do {
    line = read_line(stdin);
} while (line[0] != '$');
```

### Mid-test Loops

Finally, as we noted in Section 6.2.1, it is sometimes appropriate to test the terminating condition in the middle of a loop. In many languages this “mid-test” can be accomplished with a special statement nested inside a conditional: exit in Ada, break in C, last in Perl. In Section 6.4.2 we saw a somewhat unusual use of break to leave a C switch statement. More conventionally, C also uses break to exit the closest for, while, or do loop.

EXAMPLE 6.77
break statement in C

```c
for (;;) {
    line = read_line(stdin);
    if (all_blanks(line)) break;
    consume_line(line);
}
```

Here the missing condition in the for loop header is assumed to always be true. (C programmers have traditionally preferred this syntax to the equivalent while (1), presumably because it was faster in certain early C compilers.)

EXAMPLE 6.78
Exiting a nested loop in Ada

In some languages, an exit statement takes an optional loop-name argument that allows control to escape a nested loop. In Ada we might write

```ada
outer: loop
    get_line(line, length);
    for i in 1..length loop
        exit outer when line(i) = '$';
        consume_char(line(i));
    end loop;
end loop outer;
```

EXAMPLE 6.79
Exiting a nested loop in Perl

In Perl this would be

```perl
outer: while (<>) {             # iterate over lines of input
    foreach $c (split //) {     # iterate over remaining chars
        last outer if $c == "$"; # exit main loop if we see a $ sign
        consume_char($c);
    }
}
```

Java extends the C/C++ break statement in a similar fashion, with optional labels on loops.

## CHECK YOUR UNDERSTANDING

- 28. Describe three subtleties in the implementation of enumeration-controlled loops.
- 29. Why do most languages not allow the bounds or increment of an enumeration-controlled loop to be floating-point numbers?
- 30. Why do many languages require the step size of an enumeration-controlled loop to be a compile-time constant?
- 31. Describe the “iteration count” loop implementation. What problem(s) does it solve?
- 32. What are the advantages of making an index variable local to the loop it controls?
- 33. Does C have enumeration-controlled loops? Explain.
- 34. What is a collection (a container instance)?
- 35. Explain the difference between true iterators and iterator objects.
- 36. Cite two advantages of iterator objects over the use of programming conventions in a language like C.
- 37. Describe the approach to iteration typically employed in languages with first-class functions.
- 38. Give an example in which a mid-test loop results in more elegant code than does a pretest or post-test loop.

## 6.6 Recursion

Unlike the control-flow mechanisms discussed so far, recursion requires no special syntax. In any language that provides subroutines (particularly functions), all that is required is to permit functions to call themselves, or to call other functions that then call them back in turn. Most programmers learn in a data structures class that recursion and (logically controlled) iteration provide equally powerful means of computing functions: any iterative algorithm can be rewritten, automatically, as a recursive algorithm, and vice versa. We will compare iteration and recursion in more detail in the first subsection below. In the following subsection we will consider the possibility of passing unevaluated expressions into a function. While usually inadvisable, due to implementation cost, this technique will sometimes allow us to write elegant code for functions that are only defined on a subset of the possible inputs, or that explore logically infinite data structures.

### 6.6.1 Iteration and Recursion

As we noted in Section 3.2, Fortran 77 and certain other languages do not permit recursion. A few functional languages do not permit iteration. Most modern languages, however, provide both mechanisms. Iteration is in some sense the more “natural” of the two in imperative languages, because it is based on the repeated modification of variables. Recursion is the more natural of the two in
