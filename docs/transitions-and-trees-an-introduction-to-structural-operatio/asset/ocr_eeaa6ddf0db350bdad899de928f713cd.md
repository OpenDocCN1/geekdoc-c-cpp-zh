# Typed programming languages

In this chapter we take a look at types. We give a type system for the imperative language **Bump** introduced in Chapter 7 and another type system for the functional language **Flan** from Chapter 12. We show that both type systems are sound under the operational semantics that we have. By this we mean that a well-typed program will never exhibit the run-time errors that the type system is intended to prevent.

This chapter is intended only as a short introduction; for a very thorough treatment of type systems for programming languages, Pierce's excellent book (Pierce, 2002) is highly recommended.

# 13.1 Type systems

Most programming languages today incorporate a type system of some kind that defines a way of classifying syntactic entities. Some languages such as C have very simple type systems, while others, notably functional languages such as the languages of the ML family (Milner _et al._, 1997; INRIA, 1995–2005) and Haskell (Peyton Jones, 2003), have very strong type systems.

# 13.1.1 Why are type systems useful?

A first, very important reason for introducing a notion of type is that certain run-time errors can then be avoided by a simple compile-time analysis. Consider as a simple example the expression

```
7 + (2=3) .
```

Intuitively, this should not make sense. 7 is a numeral, that will evaluate to the integer 7, whereas (2=3) is a Boolean expression, that will evaluate to a