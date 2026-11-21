+   b) Keyword ________ introduces an overloaded-operator function definition.
+   c) To use operators on class objects, they must be overloaded, with the exception of operators ________, ________ and ________.
+   d) The ________, ________ and ________ of an operator cannot be changed by overloading the operator.
+   e) The operators that cannot be overloaded are ________, ________, ________ and ________.
+   f) The ________ operator reclaims memory previously allocated by new.
+   g) The ________ operator dynamically allocates memory for an object of a specified type and returns a(n) ________ to that type.

+   10.2 Explain the multiple meanings of the operators << and >>.
+   10.3 In what context may the name operator be used?
+   10.4 (True/False) Only existing operators can be overloaded.
+   10.5 How does the precedence of an overloaded operator compare with the precedence of the original operator?

# Answers to Self-Review Exercises

+   10.1 a) operator overloading, b) operator assignment (=), address (&), comma (,), precedence, associativity, “arity,” e) ), ++, *, :: and ::, f) delete, g) new, pointer.
+   10.2 Operator >> is both the right-shift operator and the stream extraction operator, depending on its context. Operator << is both the left-shift operator and the stream insertion operator, depending on its context.
+   10.3 For operator overloading: It would be the name of a function that would provide an overloaded version of the / operator for a specific class.
+   10.4 True.
+   10.5 The precedence is identical.

# Exercises

+   10.6 (Memory Allocation and Deallocation Operators) Compare and contrast dynamic memory allocation and deallocation operators new, new [], delete and delete [].
+   10.7 (Overloading the Parentheses Operator) One nice example of overloading the function call operator () is to allow another form of double-array subscripting popular in some programming languages. Instead of saying

```
chessBoard[ row ][ column ]
```

for an array of objects, overload the function call operator to allow the alternate form

```
chessBoard( row, column )
```

Create a DoubleSubscriptedArray that has similar features to class Array in Figs. 10.10–10.11. At construction time, the class should be able to create a DoubleSubscriptedArray of any number of rows and columns. The class should supply operator() to perform double-subscripting operations. For example, in a 3-by-5 DoubleSubscriptedArray called chessBoard, the user could write chessBoard( 1, 3) to access the element at row 1 and column 3. Remember that operator() can receive any number of arguments. The underlying representation of the DoubleSubscriptedArray could be a single-subscripted array of integers with rows * columns number of elements. Function operator() should perform the proper pointer arithmetic to access each element of the underlying array. There should be two versions of operator()—one that returns int & (so that an element of a