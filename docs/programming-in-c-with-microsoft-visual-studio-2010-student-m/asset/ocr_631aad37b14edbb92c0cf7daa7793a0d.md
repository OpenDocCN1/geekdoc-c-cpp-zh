# Lesson 3
Overloading Operators

+   - What Is Operator Overloading?
+   - Overloading an Operator
+   - Restrictions When Overloading Operators
+   - Best Practices When Overloading Operators
+   - Implementing and Using Conversion Operators
+   - Demonstration: Overloading an Operator

Many of the built-in types defined by Visual C# provide operators to enable you to perform some common operations on them. For example, Visual C# defines operators such as +, -, *, and /, which have a well-defined behavior over numeric data. However, you have also seen that the + operator can work on the string type, when its behavior is quite different; the + operator for strings concatenates strings together. This is an example of an overloaded operator.

You can implement overloaded operators for your own types. This lesson shows you how to define and implement operator overloading. It also describes some best practices you should follow when you define operators for your types.

# Objectives

After completing this lesson, you will be able to:

+   - Describe how operator overloading works.
+   - Define an overloaded operator.
+   - Explain the restrictions when overloading operators.