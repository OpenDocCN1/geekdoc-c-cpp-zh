This is now a parametric list type constructor, just like the predefined list. We can make a real mylist or an int mylist, and ML's type inference handles it in the usual way.

```
- CONS (1.0, NIL);
val it = CONS (1.0,NIL) : real mylist
- CONS (1, CONS (2, NIL));
val it = CONS (1,CONS (2,NIL)) : int mylist
```

Almost no change is necessary to the length-computing function to make it handle this new polymorphic list. We just have to use the new data constructors CONS and NIL.

```
fun myListLength NIL = 0
  | myListLength (CONS (_,tail)) =
    1 + myListLength(tail);
```

Almost anything you can do with the predefined list types you can now do with a mylist type. Here is a function to add up the elements of an int mylist. This is not polymorphic, since the use of the + operator forces ML to nail down the element type.

```
fun addup NIL = 0
  | addup (CONS(head,tail)) =
    head + addup tail;
```

With predefined list types, we would not bother to write a function like addup. As was shown in Chapter 9, it is easier to use foldr to add up an int list x just by writing foldr op + 0 x. Here is an implementation of foldr for the mylist type:

```
fun myfoldr f c NIL = c
  | myfoldr f c (CONS (a,b)) =
    f(a, myfoldr f c b);
```

We can now add up an int mylist x just by writing myfoldr op + 0 x.

In short, the type constructor mylist works just like the predefined type constructor list. Take any function that works on list types, replace nil with NIL and :: with CONS, and you have a function that works on mylist types. Of course, you would not really want to replace the predefined list types with your own list types. The point of these examples is to demonstrate the use of datatype to make polymorphic type constructors and to emphasize that there is no primitive magic to the predefined list types. They can be defined using ordinary ML constructs.