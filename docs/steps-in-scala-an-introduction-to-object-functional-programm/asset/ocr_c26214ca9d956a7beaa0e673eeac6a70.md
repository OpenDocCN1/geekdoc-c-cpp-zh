not conclusive, in the sense that we do not propose a certain way to handle the problem. The intention rather is to explore the design space and see alternative attacks. The section names are indicative of the respective approach. Also, unless stated otherwise, from now on the acronym ExP refers to the Expression Problem.

# 12.2 Data and operations

The requirements for our minimalistic expression language are that we need to model a set of operations over a set of data and we want to design both in an extensible way. Our data, which represent expressions, may come in the form of integer literals or combinations of other expressions, as for example in the case of the addition basic operation. Operations can be like the obviously needed evaluation or the string representation for each expression form. A grammar that describes the small language is the following:

```
expr ::= num | plus
plus ::= expr '+' expr
num ::= <integer literal>
```

In order to study the expression problem, we will start by first omitting the definition for plus, which we will introduce as an extension. Also, we begin by supporting a basic eval operation and we will study progressively the incorporation of a new operation repr that generates a string representation of an expression. For the rest of the chapter, we will use the nouns data and expression interchangeably to denote the one dimension of the expression problem.

# Data-centric decomposition

The straightforward object-oriented way to handle our expression language is to define a class representing our data and pack the needed operations as methods in the corresponding class, as shown in Figure 12.1.

Here, a trait abstractly defines the evaluation method signature and the concrete class NumD provides an implementation. Using this approach it is rather easy to extend our language with new kinds of expressions. For example, an expression representing the plus rule in the above grammar can be defined incrementally by PlusD.

Unfortunately, when a new operation is needed, the approach breaks down, since we have to modify every existing data class and add the new operation in its definition. As a side note, this modeling approach is in effect the Interpreter design pattern [24]. We can also call it the object-oriented decomposition.