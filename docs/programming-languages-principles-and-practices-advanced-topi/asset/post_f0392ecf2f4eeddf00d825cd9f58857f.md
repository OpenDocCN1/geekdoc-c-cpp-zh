
## Syntactic Domains

P: Program
L: Statement-list
S: Statement
E: Expression
N: Number
D: Digit
I: Identifier
A: Letter
P -> L
L -> L '; S | S
S -> I ':=' E
E -> E_1 + E_2 | E_1 - E_2 | E_1 '*' E_2
   | '(' E ')' | I | N
N -> N D | D
D -> '0' | '1' | ... | '9'
I -> IA | A
A -> 'a' | 'b' | ... | 'z'

## Semantic Domains

Domain v: Integer = {..., -2, -1, 0, 1, 2, ...}
Operations
+ : Integer x Integer -> Integer
- : Integer x Integer -> Integer
* : Integer x Integer -> Integer
Domain Env: Environment = Identifier -> Integer

## Semantic Functions

P: Program -> Environment
P[[L]] = L[[L]](Env_0)
L: Statement-list -> Environment -> Environment
L[[L_1 '; L_2]] = L[[L_2]] o L[[L_1]]
L[[S]] = S[[S]]

Figure 12.5 A denotational definition for the sample language extended with assignment statements and environments (continued)

```
S : Statement -> Environment -> Environment
S[[ I ':= ' E ]](Env) = Env & ( I = E[[E]](Env) )

E : Expression -> Environment -> Integer
E[[ E '+' E_1 ]](Env) = E[[E]](Env) + E[[E_1]](Env)
E[[ E '-' E_1 ]](Env) = E[[E]](Env) - E[[E_1]](Env)
E[[ E '*' E_1 ]](Env) = E[[E]](Env) * E[[E_1]](Env)
E[[ '(' E ')' ]](Env) = E[[E]](Env)
E[[I]](Env) = Env( I )
E[[N]](Env) = N[[N]]

N : Number -> Integer
N[[ND]] = 10 * N[[N]] + N[[D]]
N[[D]] = D[[D]]

D : Digit -> Integer
D[[ '0' ]] = 0, D[[ '1' ]] = 1, ... D[[ '9' ]] = 9
```

Figure 12.5 A denotational definition for the sample language extended with assignment statements and environments

## 12.3.6 Denotational Semantics of Control Statements

To complete our discussion of denotational semantics, we need to extend the denotational definition of Figure 12.5 to if- and while statements, with the following abstract syntax:

```
S : Statement
S -> I ':= ' E
     | 'if' E 'then' L_1 'else' L_2 'fi'
     | 'while' E 'do' L 'od'
```

As before, the denotational semantics of these statements must be given by a function from environments to environments:

```
S : Statement -> Environment -> Environment
```

We define the semantic function of the if statement as follows:

```
S[[ 'if' E 'then' L_1 'else' L_2 'fi' ]](Env) =
if E[[E]](Env) > 0 then L[[L_1]](Env) else L[[L_2]](Env)
```

Note that we are using the if-then-else construct on the right-hand side to express the construction of a function. Indeed, given F: Environment → Integer, G: Environment → Environment, and H: Environment → Environment, then the function “if F then G else H” Environment → Environment is given as follows:

```
(if F then G else H)(Env) = { G(Env), if F(Env) > 0; H(Env), if F(Env) <= 0 }
```

The semantic function for the while statement is more difficult. In fact, if we let F = S[[“while E ‘do’ L ‘od’”]], so that F is a function from environments to environments, then F satisfies the following equation:

```
F(Env) = if E[[E]](Env) <= 0 then Env else F(L[[L]](Env))
```

This is a recursive equation for F. To use this equation as a specification for the semantics of F, we need to know that this equation has a unique solution in some sense where the functions Environment → Environment. We saw a very similar situation in Section 11.6, where the definition of the factorial function also led to a recursive equation for the function. In that case, we were able to construct the function as a set by successively extending it to a so-called least-fixed-point solution, that is, the “smallest” solution satisfying the equation. A similar approach will indeed work here too, and the solution is referred to as the least-fixed-point semantics of the while-loop. The situation here is more complicated, however, in that F is a function on the semantic domain of environments rather than the integers. The study of such equations and their solutions is a major topic of domain theory. For more information, see the references at the end of the chapter.

Note that there is an additional problem associated with loops: nontermination. For example, in our sample language, the loop

```
i := 1 ;
while i do i := i + 1 od
```

does not terminate. Such a loop does not define any function at all from environments to environments, but we still need to be able to associate a semantic interpretation with it. One does so by assigning it the “undefined” value ⊥ similar to the value of an undefined identifier in an environment. In this case, the domain of environments becomes a lifted domain.

```
Environment⊥ = (Identifier -> Integer)⊥
```

and the semantic function for statements must be defined as follows:

```
S : Statement -> Environment⊥ -> Environment⊥
```

We shall not discuss such complications further.

## 12.3.7 Implementing Denotational Semantics in a Programming Language

As we have noted previously, it is possible to implement denotational semantic rules directly as a program. Since denotational semantics are based on functions, particularly higher-order functions, it is not surprising that a functional language is a natural choice as an implementation language. In this section, we briefly sketch a possible Haskell implementation for the denotational functions of our sample language. (We choose Haskell because of its minimal extra syntax; ML or Scheme would also be a good choice.)

First, consider how one might define the abstract syntax of expressions in the sample language, using a data declaration:

```
data Expr = Val Int | Ident String | Plus Expr Expr
                | Minus Expr Expr | Times Expr Expr
```

Here, as with the operational semantics, we are ignoring the semantics of numbers and simply letting values are integers (Val Int).

Suppose now that we have defined an Environment type, with a lookup and update operation (a reasonable first choice for it, as in operational semantics, would be a list of string-integer pairs). Then the “E” evaluation function can be defined almost exactly as in the denotational definitions:

```
exprE :: Expr -> Environment -> Int
exprE (Plus e1 e2) env = (exprE e1 env) + (exprE e2 env)
exprE (Minus e1 e2) env = (exprE e1 env) - (exprE e2 env)
exprE (Times e1 e2) env = (exprE e1 env) * (exprE e2 env)
exprE (Val n) env = n
exprE (Ident a) env = Lookup env a
```

Note that there is no rule for parentheses. Again in this case, the abstract syntax is in tree form, and parentheses simply do not appear.

Similar definitions can be written for statements, statement-lists, and programs. We leave the details as an exercise for the reader.

## 12.4 Axiomatic Semantics

Axiomatic semantics define the semantics of a program, statement, or language construct by describing the effect its execution has on assertions about the data manipulated by the program. The term “axiomatic” is used because elements of mathematical logic are used to specify the semantics of programming languages, including logical axioms. We discussed logic and assertions in the introduction to logic programming in Chapter 4. For our purposes, however, it suffices to consider logical assertions to be statements about the behavior of a program that are true or false at any moment during execution.

Assertions associated with language constructs are of two kinds: assertions about things that are true just before execution and assertions about the situation just before execution are called preconditions, and assertions about the situation just after execution are called postconditions. For example, given the assignment statement

```
x := x + 1
```

we would expect that, whatever value x has just before execution of the statement, its value just after the execution of the assignment is one more than its previous value. This can be stated as the precondition that x = A before execution and the postcondition that x = A + 1 after execution. Standard notation for this is to write the precondition inside curly brackets just before the construct and to write the postcondition similarly just after the construct:

```
{x = A} x := x + 1 {x = A + 1}
```

or:

```
{x = A}
x := x + 1
{x = A + 1}
```

As a second example of the use of precondition and postcondition to describe the action of a language construct, consider the following assignment:

```
x := 1 / y
```

Clearly, a precondition for the successful execution of the statement is that y ≠ 0, and then x becomes equal to 1/y. Thus we have

```
{y ≠ 0}
x := 1 / y
{x = 1/y}
```

Note that in this example the precondition establishes a restriction that is a requirement for successful execution, while in the first example, the precondition x = A merely establishes a name for the value of x prior to execution, without making any restriction whatever on that value.

Precondition/postcondition pairs can be useful in specifying the expected behavior of programs—the programmer simply writes down the conditions he or she expects to be true at each step in a program. For example, a program that sorts the array a[1] . . a[n] could be specified as follows:

```
{n ≥ 1 and for all i, 1 ≤ i ≤ n, a[i] = A[i]}
sort-program
{sorted(a) and permutation(a, A)}
```

Here, the assertions sorted(a) and permutation(a, A) mean that the elements of a are sorted and that the elements of a are the same, except for order, as the original elements of the array a.

Such preconditions and postconditions are often capable of being tested for validity during execution of the program, as a kind of error checking, since the conditions are usually Boolean expressions that can be evaluated as expressions in the language itself. Indeed, a few languages such as Eiffel and Euclid have language constructs that allow assertions to be written directly into programs. The C language also has a rudimentary but useful macro library for checking simple assertions: assert.h. Using this library and the macro assert allows programs to be terminated with an error message on assertion failure, which can be a useful debugging feature:

```
#include <assert.h>
...
assert(y != 0);
x = 1/y;
...
```
