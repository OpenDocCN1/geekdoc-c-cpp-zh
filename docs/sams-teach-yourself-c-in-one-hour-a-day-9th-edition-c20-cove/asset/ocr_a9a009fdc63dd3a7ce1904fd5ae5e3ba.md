The function implementations (definitions) use the respective formulas supplied in the question and return the area to the caller as a return value.

+   2. Let Listing 7.8 inspire you. The function prototype is as follows:
+   
+   void ProcessArray(double numbers[], int length);

+   3. The parameter result ought to be a reference for the function Area(), to be effective:
+   
+   void Area(double radius, double &result)

+   4. The default parameter should be listed at the end; otherwise, you will have a compile error. Alternatively, all parameters should have default values specified.

+   5. The function needs to return its output data by reference to the caller:
+   
+   void Calculate(double radius, double &Area, double &Circumference)
+   {
+       Area = 3.14 * radius * radius;
+       Circumference = 2 * 3.14 * radius;
+   }

# Answers for Lesson 8

# Quiz

+   1. If the compiler let you do that, it would be an easy way to break exactly what const references were meant to protect: the data being referred to that cannot be changed.

+   2. They're operators.

+   3. A memory address.

+   4. The operator -.

# Exercises

+   1. 40.

+   2. In the first overloaded variant, the arguments are copied to the called function. In the second variant, they're not copied as they're references to the variables in the caller, and the function can change them. The third variant uses pointers, which (unlike references) can be NULL or invalid, and validity needs to be ensured in such a system.

+   3. Use the const keyword:
+   
+   1: const int* pNum1 = &number;

+   4. It is assigning an integer to a pointer directly (that is, overwriting the contained memory address by an integer value). This is the correct version:
+   
+   *pointToAnInt = 9; // previously: pointToAnInt = 9;