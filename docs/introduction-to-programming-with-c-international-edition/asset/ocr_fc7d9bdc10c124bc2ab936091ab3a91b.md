# # CHAPTER SUMMARY

+   1. C++ allows you to overload operators to simplify operations for objects.

+   2. You can overload nearly all operators except ?:, ., .*, and ::.

+   3. You cannot change the operator precedence and associativity by overloading.

+   4. You can overload the subscript operator [] to access the contents of the object if desirable.

+   5. A C++ function may return a reference, which is an alias for the returned variable.

+   6. The augmented assignment operators (+=, -=, *=, /=), subscript operator [], prefix ++, and prefix -- operators are Lvalue operators. The functions for overloading these operators should return a reference.

+   7. The friend keyword can be used to give the trusted functions and classes access to a class's private members.

+   8. The operators [], ++, --, and () should be overloaded as member functions.

+   9. The << and >> operators should be overloaded as nonmember friend functions.

+   10. The arithmetic operators (+, -, *, /) and comparison operators (>, >=, ==, !=, <, <=) should be implemented as nonmember functions.

+   11. C++ can perform certain type conversions automatically if appropriate functions and constructors are defined.

+   12. By default, the memberwise shallow copy is used for the = operator. To perform a deep copy for the = operator, you need to overload the = operator.

# # Quiz

Answer the quiz for this chapter online at www.cs.armstrong.edu/liang/cpp3e/quiz.html.

# # PROGRAMMING EXERCISES

**Section 14.2**

+   **14.1** (_Use the Rational class_) Write a program that computes the following summation series using the Rational class:
+   
+   \(\frac{1}{2} + \frac{2}{3} + \frac{3}{4} + \dots + \frac{98}{99} + \frac{99}{100}\)

+   **\*14.2** (_Demonstrate the benefits of encapsulation_) Rewrite the Rational class in Section14.2 using a new internal representation. Declare an array of two integers as follows:
+   
+   int r[2];
+   
+   Use r[0] to represent the numerator and r[1] to represent the denominator. The signatures of the functions in the Rational class are not changed, so a client