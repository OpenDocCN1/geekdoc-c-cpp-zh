+   3. If only one value is returned from the module and it is a Boolean value, a value-returning function is appropriate.
+   4. If only one value is returned and it is to be used immediately in an expression, a value-returning function is appropriate.
+   5. When in doubt, use a void function. You can recode any value-returning function as a void function by adding an extra outgoing parameter to carry back the computed result.
+   6. If both a void function and a value-returning function are acceptable, use the form you feel more comfortable implementing.

Value-returning functions were included in C++ to provide a way of simulating the mathematical concept of a function. The C++ standard library supplies a set of commonly used mathematical functions through the header file cmath. A list of these appears in Appendix C.

# QUICK CHECK

![](bbox=[0.46, 0.52, 0.54, 0.58])

+   9.4.1 If a module has three In parameters and one Out parameter, should it be implemented as a void function or a value-returning function? (p. 432)
+   9.4.2 What distinguishes a value-returning function from a void function? (pp. 422–424)
+   9.4.3 Given the following function heading, how would you write a call to it that will pass it the value 98.6 and assign the result to the variable fever? (pp. 422–424)
+   bool TempCheck(float temp)
+   9.4.4 How many values are returned from a value-returning function? (p. 422)