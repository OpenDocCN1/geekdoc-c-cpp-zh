10. The TABLE function lets you consume a varray or table collection as an ordinary SQL result set.
True. A TABLE function translates a collection into an aggregate result set, which is the form of any query's result set.

# Multiple Choice:

+   11. Which of the following is a densely populated index in an Oracle varray or table collection? (Multiple answers possible)
+   A. A sequence of negative integers without any gaps in the sequence of integers
+   B. A sequence of positive integers starting at a number of your choosing without any gaps in the sequence of integers
+   C. A sequence of positive integers starting at 1 without any gaps in the sequence
+   D. A sequence of letters without any gaps in the sequence of integers
+   E. A sequence of positive integers starting at 1 with some gaps in the sequence of integers
+   B is correct. Only a sequence of integers without gaps and starting at 1 is considered densely populated.

+   12. Which of the following support string indexes? (Multiple answers possible)
+   A. PL/SQL tables
+   B. Table collections
+   C. Varray collections
+   D. Associative arrays
+   E. Java ArrayList classes
+   D is correct. Only associative arrays support string indexes.

+   13. Which of the following is a sparsely populated index in an Oracle varray or table collection? (Multiple answers possible)
+   A. A sequence of negative integers without any gaps in the sequence of integers
+   B. A sequence of positive integers starting at a number of your choosing without any gaps in the sequence of integers
+   C. A sequence of positive integers starting at 1 without any gaps in the sequence
+   D. A sequence of letters without any gaps in the sequence of integers
+   E. A sequence of positive integers starting at 1 with some gaps in the sequence of integers
+   D and E are correct. Letters implicitly have gaps even when they don't, because they're letters, not numbers, which makes them sparsely populated indexes. Any sequence of integers with gaps is sparsely populated.

+   14. Which of the following are boundary elements of collections? (Multiple answers possible)
+   A. The index value returned by the FIRST function
+   B. The index value returned by the COUNT function
+   C. The index value returned by the LIMIT function