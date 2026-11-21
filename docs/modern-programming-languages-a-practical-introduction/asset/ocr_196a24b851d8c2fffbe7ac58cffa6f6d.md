```
- fun size (One _) = 1
  |   size (Group x) = length x;
val size = fn : 'a bunch -> int
- size (One 1.0);
val it = 1 : int
- size (Group [true,false]);
val it = 2 : int
```

Here is an example of a use of bunch that does force ML to resolve the type:

```
- fun sum (One x) = x
  |   sum (Group xlist) = foldr op + 0 xlist;
val sum = fn : int bunch -> int
- sum (One 5);
val it = 5 : int
- sum (Group [1,2,3]);
val it = 6 : int
```

Because the + operator (through foldr) is applied to the list elements, ML knows that the type of the parameter to sum must be int bunch.

# 11.5 Recursively Defined Type Constructors

In the data constructors of a datatype definition, you can use the type constructor being defined. This kind of recursive definition is a source of expressive power in ML programs. Here, for example, is a definition of a type constructor called intlist, which is almost like the ML type int list.

```
datatype intlist =
  INTNIL |
  INTCONS of int * intlist;
```

Notice the recursion. The second element of the pair required by the INTCONS data constructor is of the type being defined—intlist. This new type works just like a plain int list, but with INTNIL in place of nil and with the INTCONS constructor in place of the :: operator. This illustration shows some possible values of type intlist.