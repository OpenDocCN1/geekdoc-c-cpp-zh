# Exercise 7.6

An alternative representation of the Atree would be:

```
abstype other_tree *
with
|| declarations
ordering * == * -> * -> bool
other_tree * ::= Anil (ordering *)
| Atree (ordering *) (other_tree *) (other_tree *)
```

What would be the consequences for the abstract type implementation?

The ordering function would be contained at each node in the other_tree rather than just once at the highest root in the tree.

# Exercise 7.7

A queue aggregate data structure (Standish, 1980) can be defined as either being empty or as consisting of a queue followed by an element; operations include creating a new queue, inserting an element at the end of a queue and removing the first element in a queue. The following declares a set of primitives for a polymorphic abstract type queue:

```
abstype queue *
with
qisempty = queue * -> bool
qtop = queue * -> *
qinsert = queue * -> * -> queue *
qcreate = queue *
```

Provide an implementation for this abstract type.

Just as with the array examples, there are many possible implementations and, as far as the meaning of a program is concerned, it should not matter which is chosen. The implementation rationale is often determined by algorithmic complexity, based on assumptions about the pattern of accesses and updates; however, this subject is beyond the scope of this book. For this abstype, it is possible to use a simple list as the underlying type, however the following construction shows an equally valid alternative:

```
queue_type * ::= Qnil | Queue (queue *, *)
queue * == queue_type *
qtop Qnil = error "Queue: empty queue"
qtop (Queue (Qnil, qfirst)) = qfirst
qtop (Queue (qrest, qfirst)) = qtop qrest
qisempty aq = (aq = Qnil)
qinsert queue item = Queue (queue, item)
qcreate = Qnil
```