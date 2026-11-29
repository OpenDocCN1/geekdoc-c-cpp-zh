(hour,seq):

Note that this still leaves a 2-byte “hole” (unused space) in a Readout and siz eof(Readout)==8. The reason is that we need to maintain alignment when we put two objects next to each other, say, in an array of Readouts. The size of an array of 10 Readout objects is 10*siz eof(Readout).

It is usually best to order members for readability and sort them by size only if there is a demonstrated need to optimize.

Use of multiple access specifiers (i.e., public, private, or protected) can affect layout (§20.5).

ptg10564057

# 8.2.2 struct Names

The name of a type becomes available for use immediately after it has been encountered and not just after the complete declaration has been seen. For example:

```
struct Link {
Link* previous;
Link* successor;
};
```

However, it is not possible to declare new objects of a struct until its complete declaration has been seen. For example:

```
struct No_good {
No_good member; // error : recursive definition
};
```