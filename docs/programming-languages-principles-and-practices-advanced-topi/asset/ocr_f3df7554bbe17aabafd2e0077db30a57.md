functional languages (Chapter 3), expressions in programs share an important property with mathematical expressions. We call this shared property the **substitution rule** (or sometimes **referential transparency**). According to this rule, any two expressions in a program that have the same value may be substituted for each other anywhere in the program. In other words, their values always remain equal, regardless of the context in which they are evaluated. For example, if x and y have the same value at one point in a referentially transparent program, then they always have the same value<sup>3</sup> and may be freely substituted for each other anywhere. (Note that this prohibits x and y from being variables in the programming language sense. Instead, they must be constants.)

Referential transparency allows a very strong form of delayed evaluation to be used that has important theoretical and practical consequences. It is called **normal order evaluation**. A precise mathematical definition can be given in the context of the lambda calculus, as was explained briefly in Chapter 3. For our purposes in this section, normal order evaluation of an expression means that each operation (or function) begins its evaluation *before* its operands are evaluated, and each operand is evaluated only if it is needed for the calculation of the value of the operation.

As an example of normal order evaluation, consider the following functions (in C syntax):

```
int double(int x){
return x + x;
}

int square(int x){
return x * x;
}
```

Now consider the expression square(double(2)). Using normal order evaluation, the call to square is replaced by double(2)*double(2) without evaluating double(2), and then double(2) is replaced by 2 + 2, so that the following sequence of replacements occurs:

square(double(2)) => double(2)*double(2) => (2 + 2)*(2 + 2)

Only after these replacements occur is the expression evaluated, typically in left-to-right order:

(2 + 2)*(2 + 2) => 4 * (2 + 2) => 4 * 4 => 16

Note how this differs from applicative order evaluation, which evaluates the call to double before the call to square, and would result in the following sequence of replacements (with evaluation intermingled):

square(double(2)) => square(2 + 2) => square(4) => 4 * 4 => 16

Normal order evaluation implements a kind of code inlining, in which the bodies of functions are substituted at their call sites *before* evaluation occurs; see footnote 2.

*As long as we are in the scope of a particular declaration of these variables. Obviously, different declarations may cause different values to be associated with these names.