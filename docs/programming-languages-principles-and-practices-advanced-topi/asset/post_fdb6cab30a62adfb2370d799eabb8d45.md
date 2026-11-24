
## Logic Programming

| Section | Title | Page |
|---|---|---|
| 4.1 | Logic and Logic Programs | 105 |
| 4.2 | Horn Clauses | 109 |
| 4.3 | Resolution and Unification | 111 |
| 4.4 | The Language Prolog | 115 |
| 4.5 | Problems with Logic Programming | 126 |
| 4.6 | Curry: A Functional Logic Language | 131 |

## CHAPTER 4

Logic, the science of reasoning and proof, has existed since the time of the ancient Greek philosophers. Mathematical, or symbolic, logic, the theory of mathematical proofs, began with the work of George Boole and Augustus De Morgan in the middle of the 1800s. Since then, logic has become a major mathematical discipline and has played a significant role in the mathematics of the twentieth century, particularly with respect to the famous incompleteness theorems of Kurt Gödel. (See the Notes and References.)

Logic is closely associated with computers and programming languages in a number of ways. First, computer circuits are designed with the help of Boolean algebra, and Boolean expressions and data are almost universally used in programming languages to control the actions of a program. Second, logical statements are used to describe **axiomatic semantics**, or the semantics of programming language constructs. Logical statements can also be used as formal specifications for the required behavior of programs, and together with the axiomatic semantics of the language, they can be used to prove the correctness of a program in a purely mathematical way.

In the opposite direction, computers are used as tools to implement the principles of mathematical logic, with programmers creating programs that can construct proofs of mathematical theorems using the principles of logic. These programs, known as **automatic deduction systems** or **automatic theorem provers**, turn proofs into computation. Experience with such programs in the 1960s and 1970s led to the major realization that the reverse is also true: Computation can be viewed as a kind of proof. Thus, logical statements, or at least a restricted form of them, can be viewed as a programming language and executed on a computer, given a sophisticated enough interpretive system. This work, primarily by Robinson, Colmerauer, and Kowalski (see the Notes and References), led to the programming language **Prolog**. The development of efficient Prolog interpreters in the late 1970s, particularly at the University of Edinburgh, Scotland, resulted in a tremendous increase in interest in logic programming systems.

Then, in 1981, Prolog achieved almost instant fame when the Japanese government announced that it would serve as the base language for the Fifth Generation Project, whose goal was the development of advanced computer systems incorporating reasoning techniques and human language understanding. The project ended somewhat inconclusively in 1992. Nevertheless, a significant amount of research and development of logic programming systems occurred as a result. Prolog remains today the most significant example of a logic programming language.

In the following sections, we will first give a brief introduction to mathematical logic and the way logic can be used as a programming language. Next, we turn our attention to a description of Prolog and the techniques of writing Prolog programs. We also give a brief description of the principles behind the operation of a Prolog system, and some of the weaknesses of these systems. Finally, we describe some of the additional work on equational and constraint logic systems.

### 4.1 Logic and Logic Programs

Before you can learn about logic programming, you need to know a little bit about mathematical logic. The kind of logic used in logic programming is the first-order predicate calculus, which is a way of formally expressing logical statements, that is, statements that are either true or false.

### EXAMPLE 1

The following English statements are logical statements:

- 0 is a natural number.
- 2 is a natural number.
- For all x, if x is a natural number, then so is the successor of x.
- 21 is a natural number.

A translation into predicate calculus is as follows:

```
natural(0).
natural(2).
For all x, natural(x) → natural(successor(x)).
natural(21).
```

Among these logical statements, the first and third statements can be viewed as axioms for the natural numbers: statements that are assumed to be true and from which all true statements about natural numbers can be proved. Indeed, the second statement can be proved from these axioms, since 2 = successor(successor(0)) and natural(0) ∧ natural(successor(0)) ∧ natural(successor(successor(0))). The fourth statement, on the other hand, cannot be proved from the axioms and so can be assumed to be false.

First-order predicate calculus classifies the different parts of such statements as follows:

- 1. Constants. These are usually numbers or names. Sometimes they are called atoms, since they cannot be broken down into subparts. In Example 1, 0 is a constant.
- 2. Predicates. These are names for functions that are true or false, like Boolean functions in a program. Predicates can take a number of arguments. In Example 1, the predicate natural takes one argument.
- 3. Functions. First-order predicate calculus distinguishes between functions that are true or false—these are the predicates—and all other functions, like successor in Example 1, which represent non-Boolean values.
- 4. Variables That Stand for as yet Unspecified Quantities. In Example 1, x is a variable.
- 5. Connectives. These include the operations and, or, and not, just like the operations on Boolean data in programming languages. Additional connectives in predicate calculus are implication, signified by →, and equivalence, indicated by ↔. These are not really new operations: a → b means that b is true whenever a is true. This is equivalent to the statement b or not a. Also a ↔ b means the same as (a → b) and (b → a).

### EXAMPLE 2

The following are logical statements in English:

- A horse is a mammal.
- A human is a mammal.
- Mammals have four legs and no arms, or two legs and two arms.
- A horse has no arms.
- A human has arms.
- A human has no legs.
