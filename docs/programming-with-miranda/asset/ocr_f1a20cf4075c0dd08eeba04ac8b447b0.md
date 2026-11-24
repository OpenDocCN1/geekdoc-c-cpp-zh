```
mixedpair * ** ::= MixedPair (*,**)
mixedfst :: mixedpair * ** -> *
mixedfst (MixedPair (a,b)) = a
```

# New algebraic types from old

So far, all the examples of constructors have had built-in underlying types; however, it is often useful to build upon user-defined algebraic types to create more complex types that better represent the real-world data. The following example uses the algebraic type coords to create a new, curried, algebraic type line which represents a straight line in three-dimensional space:

```
line ::= Line (coords) (coords)
```

The following example using line shows both:

+   1. A name definition using the constructor coords inside the constructor Line.
+   2. A function definition line_midpoint, where the function pattern only needs to deconstruct the outer layer and therefore only uses the constructor Line:

```
line ::= Line coords coords
aline = Line (Coords(0,0,0)) (Coords (10.0,10.0,10.0))
midpoint :: coords -> coords -> coords
midpoint (Coords (x1,y1,z1)) (Coords (x2,y2,z2))
= Coords ((x1 + x2)/2, (y1 + y2)/2, (z1 + z2)/2)
line_midpoint :: line -> coords
line_midpoint (Line x y) = midpoint x y
```

# Functional algebraic types

Just as functions have been considered as values that may appear as the components of lists or tuples, it is possible for them to provide the underlying type for algebraic types, which is often useful when trying to model a dynamic relationship between objects. This is demonstrated in the following example, where a new type is created to hold both a list of components, together with a function which operates on their price to cater for accounting details such as calculating profit margins: