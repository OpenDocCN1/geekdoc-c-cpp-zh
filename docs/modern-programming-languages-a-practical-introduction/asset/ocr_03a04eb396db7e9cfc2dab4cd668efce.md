Exercise 9 Implement append (from Exercise 4) in a recursive, functional style (but still object oriented), as was done for length in this chapter.

+   Exercise 10 Create a class Int with the following components:
+   a. A field to store an int value.
+   b. A constructor so that new Int( x ) creates an Int object that stores the int value x.
+   c. An instance method toString so that x.toString() returns the value of the Int object x in String form.
+   d. An instance method plus so that x.plus( y ) returns a new Int object whose value is the value of the Int x plus the value of the Int y. There should be no side effects.
+   e. Instance methods minus, times, and div, similar to the plus method described above. (The div method should perform integer division, like the / operator on int values.)
+   f. An instance method isPrime so that x.isPrime() returns true if the value of the Int x is a prime number.

In some object-oriented languages, like Smalltalk, absolutely everything is an object—integers, booleans, characters, strings, everything. In such languages, arithmetic really works a bit like this exercise, though the language may provide a more natural syntax for operators.

Exercise 11 The primitive type long in Java has the same operators as int, but uses twice as many bits—64-bit, twos-complement binary representation. Modify the Int class from Exercise 10 to make it work entirely with long values instead of int values. Compare the two implementations of the Int class, and make a list of all the changes you had to make.

+   Exercise 12 Create an IntVar class with the following components:
+   a. A field to store an Int reference (using the Int class from Exercise 10).
+   b. A constructor so that new IntVar() creates an Int object in an uninitialized state.
+   c. An instance method write so that x.write( y ) stores the Int y in the IntVar x.
+   d. An instance method read so that x.read() returns the Int reference stored in the IntVar x. The behavior of x.read() is undefined if the IntVar x is in an uninitialized state.