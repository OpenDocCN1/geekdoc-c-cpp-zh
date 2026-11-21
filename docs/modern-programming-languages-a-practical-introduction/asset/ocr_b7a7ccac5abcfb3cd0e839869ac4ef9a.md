Notice that every non-leaf node has four children—one for each clause in the program, in order. The proof tree exactly matches the trace of the solve function in the previous section. Once you understand the connection, you might prefer to work with proof trees where the nothing nodes are suppressed. Some people draw them this way:

![](bbox=[0.35, 0.24, 0.62, 0.39])

This compressed form shows one child for every clause whose head unifies with the first goal term, instead of one child for every clause in the program.

Proof trees can be used to give a more abstract account of Prolog's execution model:

> Given a program and a query, a Prolog language system must act in the order given by a depth-first, left-to-right traversal of the proof tree.

It need not use the method of the previous section to explore the proof tree. It need not actually construct the proof tree. But it must find successes in the proof-tree order. More than that: it must use clauses in the proof-tree order, even in branches of the tree that do not lead to successes. As you will see below, Prolog clauses can have side effects, such as printing on the screen or altering the database. These side effects must occur in the proof-tree order.

# Infinite Proof Trees

By the above definition, a proof tree can easily be infinite. For example, consider this program:

```
p :- p.
p.
```

Here is part of the infinite proof tree for the query p: