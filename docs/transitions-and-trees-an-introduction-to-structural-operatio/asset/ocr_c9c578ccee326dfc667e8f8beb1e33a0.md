truth value. If an interpreter of *Bims* tried to evaluate the above expression, it would cause a run-time error.

If we therefore give each expression a type, which is either the integer type Int or the type of truth values Bool, and require that in a sum expression a₁ + a₂ both subexpressions must have type Int, we can immediately rule out ill-fated examples such as the above. The use of types has become important in the setting of program analysis for computer and network security.

Another reason for introducing a notion of type is that the classification of data at compile-time will aid in better memory allocation and better efficiency. For instance, floating-point numbers, booleans, integers and strings have different memory requirements.

A third reason for introducing types is that of readability. It is often easier to read a large program if its variables are labelled according to their type and if its procedures/methods/functions are labelled according to the types of their parameters and return value.

# 13.1.2 The components of a type system

The notion of a type system originates in logic. Originally, the idea was introduced by Bertrand Russell and Alfred North Whitehead in *Principia Mathematica* (Russell and Whitehead, 1910) in order to deal with paradoxes in the foundations of set theory. A later development that became particularly important to programming language theory was Church’s type system for the λ-calculus (Church, 1940).

Our presentation in this chapter will reveal that the mode of defining a type system is in many ways similar to that of defining a structural operational semantics. In particular, in both cases, the definition is syntax-directed and contains a collection of rules.

The definition of a type system must contain the following.

+   • A definition of the syntactic category of *types*.
+   • For the elements of each syntactic category in the programming language, a definition of the form of *type judgments*.
+   • For the elements of each syntactic category, a set of *type rules* that define the valid type judgments.

# 13.1.3 Type checking and type inference

Traditionally, type systems have been used to classify programs by means of *type checking*: given an assignment of types to data entities in program P,