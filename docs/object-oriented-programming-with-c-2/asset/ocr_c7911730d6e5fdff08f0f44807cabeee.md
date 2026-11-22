+   - The following operators can not be overloaded with either member functions or friend functions:
+     - . The dot operator
+     - :: The scope resolution operator
+     - ?: The conditional operator
+     - .* The pointer to member operator
+   - The following operators can not be overloaded with friend functions
+     - () Function call operator
+     - = Assignment operator
+     - [] Array subscription operator
+     - -> Class pointer operator

# REVIEW QUESTIONS

+   15.1 What is operator overloading? Why do we need it?
+   15.2 Write the general form of an operator overloading function.
+   15.3 Mention the difference between overloading a unary operator and a binary operator.
+   15.4 Can we overload the array subscription operator? Give an example.
+   15.5 Can we overload the function call operator (?) Give an example.
+   15.6 Why do we need to overload new and delete operators? Explain.
+   15.7 When do we require friend functions in operator overloading? Give an example situation.
+   15.8 Write the syntax of the overloading functions for the insertion operator ( >> ) and extraction operator (<<).
+   15.9 What is typecasting?
+   15.10 How do you convert from basic type to derived type and vice-versa. Explain.
+   15.11 How do you convert from one derived type to another derived type and vice-versa. Explain.
+   15.12 List the operators, which can not be overloaded.

# True or False Questions

+   15.1 New operators can not be created through overloading, only existing operators can be overloaded.
+   15.2 A unary operator overloading function requires one argument.
+   15.3 A binary operator overloading function requires two arguments.
+   15.4 Overloading functions should be member functions of classes.
+   15.5 We do not require friend functions in operator overloading at all.
+   15.6 + operator can be overloaded in a class to perform subtraction.
+   15.7 Conversion from basic type to derived type is done with the help of a constructor with the basic type as its argument.
+   15.8 Conversion from basic type to derived type can be done by overloading = in the class.
+   15.9 Overloading the basic type casting operator does conversion from derived type to basic type.
+   15.10 All the operators can be overloaded.