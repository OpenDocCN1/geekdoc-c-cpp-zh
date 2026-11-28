
traversal, but a simple remark breaks the argument: in an object-oriented context we could use interfaces. Instead of passing a closure around, we can pass the implementation of the interface but depending on the programming language we may have to take care of the free variables. In a language with support for closures, free variables are handled by the language itself, i.e., the compiler. It is just that closures make our programming experience a lot easier and certainly more concise.

### Iteration strategy

Iteration has a linear feeling, although the underlying collection could be a graph. What we get is a series of items one after the other, but does this mean the underlying data structure is an array? What decides how to select the items that are given in the linear fashion expected by the iteration procedure? For a tree, there is, for example, breadth-first and depth-first traversals and the latter can be pre-order or post-order, to name just a few combinations.

### Uniformity of implementation

Each collection has its own special characteristics. Structure is probably the most notable diverse feature and the one that normally dictates how iteration/traversal is going to be implemented. But abstraction has always sought after and even favored in programming. The question is: Can we provide a general iteration/traversal implementation for which specific details regarding each collection can just be plugged in? What are the characteristics that can be abstracted over? How can we accommodate radically different structures (compare an array with an acyclic directed graph)?

### Interchangeability between approaches

Software engineers with a mathematical background, a keen eye for abstractions, relevant experience or a functional-oriented background tend to look for mathematical notations. These notions can be “algebraic properties” “duality” or “isomorphism” to name just a few. We might wonder, for instance: Can we derive one approach from the other? If that is the case, then we say that the approaches are isomorphic, that is there is always an algorithm so that given one of the approaches we can derive the other. So, what is the case with iteration and traversal?

Exercise 11.6 Derive a traversal-based implementation from an iterator-based implementation.

Exercise 11.7 This is harder. Derive an iterator-based implementation from a traversal-based implementation.

## The expression problem

### 12.1 Introduction

The expression problem, also known as the extensibility problem, refers to the situation where we need to extend the data types of a program as well as the operations on them, with two constraints: (a) we do not want to modify existing code and (b) we want to be able to resolve types statically. Thus, the essence of the expression problem lies in the type-safe incremental modification to both the data types and their corresponding operations, without recombination and with the support/use of static typing.

At the heart of the expression problem is the Separation of Concerns principle. Since its inception about forty years ago by Edsger Wybe Dijkstra [19], the Separation of Concerns principle has been elevated to one of the cornerstones of software engineering. In plain words what it states is that when tackling a problem we have to identify the different concerns that apply to the specific problem and then try to separate them. By separating the concerns, we produce untangled, clearer code, thus reducing the software complexity and increasing maintainability.

Of course, separation of concerns is only half the truth. We can identify our concerns and successfully separate them, but at some point we will need to recombine them: after all, they are parts of the original problem.

So, what exactly do we separate and then recombine in the expression problem? Data and operations are two different dimensions. Incremental modifications to these dimensions should be done independently and in an extensible way. At any point, we should be able to recombine the independent extensions, so that modified data are combined with modified operations.

In the following, we will see how the expression problem appears in the setting of a common and well understood problem space: the design of an interpreter for a minimalistic expression language. We will study the problem by applying several techniques, using along the way several features of Scala. Our results are not conclusive, in the sense that we do not propose a certain way to handle the problem. The intention rather is to explore the design space and see alternative attacks. The section names are indicative of the respective approach. Also, unless stated otherwise, from now on the acronym ExP refers to the Expression Problem.

### 12.2 Data and operations

The requirements for our minimalistic expression language are that we need to model a set of operations over a set of data and we want to design both in an extensible way. Our data, which represent expressions, may come in the form of integer literals or combinations of other expressions, as for example in the case of the addition basic operation. Operations can be like the obviously needed evaluation or the string representation for each expression form. A grammar that describes the small language is the following:

```
expr ::= num | plus
plus ::= expr '+' expr
num ::= <integer literal>
```

In order to study the expression problem, we will start by first omitting the definition for plus, which we will introduce as an extension. Also, we begin by supporting a basic eval operation and we will study progressively the incorporation of a new operation repr that generates a string representation of an expression. For the rest of the chapter, we will use the nouns data and expression interchangeably to denote the one dimension of the expression problem.

### Data-centric decomposition

The straightforward object-oriented way to handle our expression language is to define a class representing our data and pack the needed operations as methods in the corresponding class, as shown in Figure 12.1.

Here, a trait abstractly defines the evaluation method signature and the concrete class NumD provides an implementation. Using this approach it is rather easy to extend our language with new kinds of expressions. For example, an expression representing the plus rule in the above grammar can be defined incrementally by PlusD.

Unfortunately, when a new operation is needed, the approach breaks down, since we have to modify every existing data class and add the new operation in its definition. As a side note, this modeling approach is in effect the Interpreter design pattern [24]. We can also call it the object-oriented decomposition.

```
trait BaseD { // our base data trait
  def eval: Int
}

class NumD(value: Int) extends BaseD {
  def eval = value
}

class PlusD(a: BaseD, b: BaseD) extends BaseD {
  def eval = a.eval + b.eval
}
```

Figure 12.1 Data-centric decomposition for the expression problem.

### Operation-centric decomposition

Dual to the previous approach is the so-called operation-centric decomposition or functional decomposition. This may not seem so obvious from an object-oriented perspective but is again based on another pattern, the Visitor design pattern. The central idea is to make operations first-class citizens in our design by behaviorally separating them from the corresponding data. So, our expression language looks like this:

```
trait BaseD {
  def perform(op: BaseOp)
}
```

```
trait BaseOp {
  def compute(data: BaseD)
}
```

```
class NumD(val value: Int) extends BaseD {
  def perform(op: BaseOp) {...}
}
```

In effect, we have abstracted away any operation by defining a perform method. In the above design, our data, represented by BaseD, abstractly reference its operations by the op parameter of the perform method. At the same time, our operations, represented by BaseOp, abstractly reference the data they are applied to by the data parameter of their compute method. This gives the impression we have solved our problem by possessing a fully extensible design for both of our concerns: data and
