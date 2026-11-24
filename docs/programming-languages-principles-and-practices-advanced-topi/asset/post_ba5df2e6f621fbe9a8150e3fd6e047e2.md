
If y is 0 when this code is executed, the program halts and an error message, such as

```
Assertion failed at test.c line 27: y != 0
Exiting due to signal SIGABRT
...
```

is printed. One can get this same kind of behavior by using exceptions in a language with exception handling:

```
if (y != 0) throw Assertion_Failure();
```

An axiomatic specification of the semantics of the language construct C is of the form

```
{P} C {Q}
```

where P and Q are assertions; the meaning of such a specification is that, if P is true just before the execution of C, then Q is true just after the execution of C.

Unfortunately, such a representation of the action of C is not unique and may not completely specify all the actions of C. In the second example, for instance, we did not include in the postcondition the fact that y != 0 continues to be true after the execution of the assignment. To specify completely the semantics of the assignment to x, we must somehow indicate that x is the only variable that changes under the assignment (unless it has aliases). Also, y != 0 is not the only condition that will guarantee the correct evaluation of the expression: 1/y: y > 0 or y < 0 will do as well. Thus, writing an expected precondition and an expected postcondition will not always precisely determine the semantics of a language construct.

What is needed is a way of associating to the construct C a general relation between precondition P and postcondition Q. The way to do this is to use the property that programming is a goal-oriented activity: We usually know what we want to be true after the execution of a statement or program, and the question is whether the known conditions before the execution will guarantee that this becomes true. Thus, postcondition Q is assumed to be given, and a specification of the semantics of C becomes a statement of which preconditions P of C have the property that {P} C {Q}. To the uninitiated this may seem backward, but it is a consequence of working backward from the goal (the postcondition) to the initial requirements (the precondition).

In general, given an assertion Q, there are many assertions P with the property that {P} C {Q}. One example has been given: For 1/y to be evaluated, we may require that y != 0 or y > 0 or y < 0. There is one precondition P, however, that is the most general or weakest assertion with the property that {P} C {Q}. This is called the weakest precondition of postcondition Q and construct C and is written wp(C,Q).

In the example, y != 0 is clearly the weakest precondition such that 1/y can be evaluated. Both y > 0 and y < 0 are stronger than y != 0, since they both imply y != 0. Indeed, P is by definition weaker than R if R implies P (written in logical form as R -> P). Using these definitions we have the following restatement of the property {P} C {Q}:

```
{P} C {Q} if and only if P -> wp(C,Q)
```

Finally, we define the axiomatic semantics of the language construct C as the function wp(C,_) from assertions to assertions. This function is a predicate transformer in that it takes a predicate as argument and returns a predicate result. It also appears to work backward, in that it computes the weakest precondition from any postcondition. This is a result of the goal-oriented behavior of programs as described earlier.

Our running example of the assignment can now be restated as follows:

```
wp< x := 1 / y , x = 1 / y > = { y != 0 }
```

As another example, consider the assignment x := x + 1 and the postcondition x > 0:

```
wp< x := x + 1 , x > 0 > = { x > -1 }
```

In other words, for x to be greater than 0 after the execution of x := x + 1, x must be greater than -1 just prior to execution. On the other hand, if we have no condition on x but simply want to state its value, we have:

```
wp< x := x + 1 , x = A > = { x = A - 1 }
```

Again, this may seem backward, but a little reflection should convince you of its correctness. Of course, to determine completely the semantics of an assignment such as x := E, where x is a variable and E is an expression, we need to compute wp< x := E , Q > for any postcondition Q. This is done in Section 12.4.2, where the general rule for assignment is stated in terms of substitution. First, we will study wp a little further.

## 12.4.1 General Properties of wp

The predicate transformer wp(C,Q) has certain properties that are true for almost all language constructs C, and we discuss these first, before giving axiomatic semantics for the sample language. The first of these is the following:

### Law of the Excluded Miracle

```
wp(C, false) = false
```

This states that nothing a programming construct C can do will make false into true—if it did it would be a miracle!

### Distributivity of Conjunction

```
wp(C, P and Q) = wp(C, P) and wp(C, Q)
```

Two more properties regard the implication operator “→” and the “or” operator (also called disjunction):

### Law of Monotonicity

```
if Q → R then wp(C, Q) → wp(C, R)
```

### Distributivity of Disjunction

```
wp(C, P) or wp(C, Q) → wp(C, P or Q)
```

with equality if C is deterministic.

The question of determinism adds a complicating technicality to the last law. Recall that some language constructs can be nondeterministic, such as the guarded commands discussed in Chapter 9. An example of the need for a weaker property in the presence of nondeterminism is discussed in Exercise 12.35. However, the existence of this exception serves to emphasize that, when one is talking about any language construct C, one must be extremely careful. Indeed, it is possible to invent complex language mechanisms in which all of the foregoing properties become questionable without further conditions. (Fortunately, such situations are rare.)

## 12.4.2 Axiomatic Semantics of the Sample Language

We are now ready to give an axiomatic specification for our sample language. We note first that the specification of the semantics of expressions alone is not something that is commonly included in an axiomatic specification. In fact, the assertions involved in an axiomatic specifier are primarily statements about the side effects of language constructs; that is, they are statements involving identifiers and environments. For example, the assertion Q = {x > 0} is an assertion about the value of x in an environment. Logically, we could think of Q as being represented by the set of all environments for which Q is true. Then logical operations can be represented by set theoretic operations. For example, P → Q is the same as saying that every environment for which P is true is in the set of environments for which Q is true—in other words, that P is contained in Q as sets.

We will not pursue this translation of logic into set theory. We will also skip over the specification of expression evaluation in terms of weakest preconditions and proceed directly to statements, environments, and control.

The abstract syntax for which we will define the wp operator is the following:

```
P -> L
L -> L1 ';' L2 | S
S -> I := '=' E
   | 'if' E 'then' L1 'else' L2 'fi'
   | 'while' E 'do' L 'od'
```

Syntax rules such as P -> L and L -> S do not need separate specifications,1 since these grammar rules simply state that the wp operator for a program P is the same as for its associated statement-list L, and similarly, if a statement-list L is a single statement S, then L has the same axiomatic semantics as S. The remaining four cases are treated in order. To simplify the description we will suppress the use of quotes; code will be distinguished from assertions by the use of a different typeface.

### Statement-lists.

For lists of statements separated by a semicolon, we have

wp(L1 ; L2, Q) = wp(L1, wp(L2, Q))

This states that the weakest precondition of a series of statements is essentially the composition of the weakest preconditions of its parts. Note that since wp works “backward” the positions of L1 and L2 are not interchanged, as they are in denotational semantics.

### Assignment Statements.

The definition of wp for the assignment statement is as follows:

wp(I := E, Q) = Q[E/I]

This rule involves a new notation: Q[E/I], Q[E/I] is defined to be the assertion Q, with E replacing all free occurrences of the identifier I in Q. The notion of “free occurrences” was discussed in Chapter 4; it also

If we did have to write semantics for a program, we would have to change its designation from P to Prog, say, since we have been using P to refer to a precondition.
