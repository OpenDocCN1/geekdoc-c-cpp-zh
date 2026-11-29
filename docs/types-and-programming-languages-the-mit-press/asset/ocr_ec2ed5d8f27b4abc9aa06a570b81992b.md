base types such as Nat and Bool, and term-language extensions such as let and fix. These extra constructs can be added straightforwardly to the pure system, and we will use them freely in the examples that follow.

# 23.4 Examples

We now develop several examples of programming with polymorphism. To warm up, we start with a few small but increasingly tricky examples, showing some of the expressive power of System F. We then review the basic ideas of “ordinary” polymorphic programming with lists, trees, etc. The last two subsections introduce typed versions of the Church encodings of simple algebraic datatypes like booleans, numbers, and lists that we saw in Chapter 5 for the untyped lambda-calculus. Although these encodings are of small practical importance—it is easier to compile good code for these important features if they are built into high-level programming languages as primitives—they make excellent exercises for understanding both the intricacies and the power of polymorphism. In Chapter 24, we will see some additional applications of polymorphism in the domain of modular programming and abstract data types.

# Warm-ups

We have seen already how type abstraction and application can be used to define a single polymorphic identity function

```
`id = \X. \X:X. x;`
```

+   ▶ id : ∀X. X → X

and instantiate it to yield any concrete identity function that may be required:

```
`id [Nat];`
```

+   ▶ <fun> : Nat → Nat

```
`id [Nat] 0;`
```

+   ▶ 0 : Nat

A more useful example is the polymorphic doubling function:

```
`double = \X. \f:X→X. \a:X. f (f a);`
```

+   ▶ double : ∀X. (X→X) → X → X