The formation rules are as follows:

```
A ::= n | X | a1 +a2 | a1 *a2 | (a1)
b ::= a1 = a2 | a1 < a2 | ¬b1 | b1 ∧ b2 | (b1)
S ::= X := a | skip | S1; S2 | if b then S1 else S2
    | while b do S | call M | o := OE
O ::= ε | O, o
OE ::= O | new c.O
M ::= OE.m
X ::= OE.x
Dv ::= var x := a; Dv | ε
Dm ::= method m is S; Dm | ε
Do ::= object o := O; Do | ε
Dc ::= class c is Dv Dm Do end; Dc | ε
P ::= Dv Dc D S
```

The most notable new features of the syntax of Coat are the following.

+   - The introduction of *programs* $P$ and *class declarations* $Dc$. A program $P$ consists of a series of declarations followed by a statement $S$. The declarations are the following: first, a declaration of global variables $Dv$, next, a declaration of classes $Dc$ (wherein the global variables may be mentioned), and finally a declaration of objects $Do$. These objects must be created as instances of the classes by means of dynamical object creation.
+   - The introduction of *dynamically created objects* using `new c`. This creates a new instance of the class $c$.
+   - We introduce *object path expressions* $OE$: these describe a path of object names that describes the path to an object variable or method. Notice that the first object in the path can be dynamically created using the `new` construct. Otherwise, the object path is an object sequence, i.e. a sequence of known object names.

Example 9.3 Figure 9.2 shows an example of a Coat program. In the example, we declare the following.

+   - Three global variables, x, y and w.
+   - A class *tiny* with an instance variable z and a method called *increase*. This method updates the value of the global variable y and adds it to the instance of z.
+   - An object *increaser*, which is an instance of the class *tiny*.