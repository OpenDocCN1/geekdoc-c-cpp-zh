Recursive definitions appear in many different contexts throughout theoretical computer science and mathematics and are central to the study of programming language semantics and program verification.

In this, the last chapter of the book, we present a general result which will allow us to

+   - establish sufficient criteria for the existence and uniqueness of a minimal solution to a recursive definition
+   - find a way to compute the minimal solution to any recursive definition that satisfies these criteria.

As an important application we can now prove that the big-step semantics of Bims presented in Chapter 4 and the denotational semantics of Bims found in Chapter 14 are equivalent. We do this in Section 15.8.

# 15.1 A first example

In this section we present an example of a recursive definition and analyze its properties. We shall see that

+   - We can think of a recursive definition as an equation
+   - An object which satisfies a recursive definition is a solution to this underlying equation.

# 15.1.1 A recursively defined language

We define a language $L_S$ by the following recursive definition:

```
$L_S = \{a\}L_S\{b\} \cup \{c\} \cup L_S.$ (15.1)
```