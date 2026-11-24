![](bbox=[0.153, 0.143, 0.856, 0.292])

Figure 7.1 Sample Atree.

# Exercise 7.6

An alternative representation of the Atree would be:

```
abstype other_tree *
with
|| declarations

ordering * == * -> * -> * -> bool
other_tree * ::= Anil (ordering *) (other_tree *) (other_tree *)
| ATree (ordering *)
```

What would be the consequences for the abstract type implementation?

# 7.3.2 Arrays as abstract types—alternative implementations

The following example demonstrates the usefulness of concealing a particular representation of an abstract type from the programmer. The first implementation of array could be replaced by an implementation as a list of tuples, without altering its public interface.

# An array as a list of lists

This implementation shows an abstract type representation of a two-dimensional array, where an array may be defined as a fixed size aggregate data structure whose elements may be changed or retrieved by reference to an index.