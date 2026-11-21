+   2. Self-Test Exercise 17 asked you to overload the operator >> and the operator << for a class Pairs. Complete and test this exercise. Implement the default constructor and the constructors with one and two int parameters. The one-parameter constructor should initialize the first member of the pair; the second member of the pair is to be 0.
+   
+   Overload binary operator+ to add pairs according to the rule
+   (a, b) + (c, d) = (a + c, b + d)
+   
+   Overload operator- analogously.
+   
+   Overload operator* on Pairs and int according to the rule
+   (a, b) * c = (a * c, b * c)
+   
+   Write a program to test all the member functions and overloaded operators in your class definition.

+   3. Self-Test Exercise 18 asked you to overload the operator >> and the operator << for a class Percent. Complete and test this exercise. Implement the default constructor and the constructor with one int parameter. Overload the + and – operators to add and subtract percents. Also, overload the * operator to allow multiplication of a percent by an integer.
+   
+   Write a program to test all the member functions and overloaded operators in your class definition.

# PROGRAMMING PROJECTS

Programming Projects require more problem-solving than Practice Programs and can usually be solved many different ways. Visit www.myprogramminglab.com to complete many of these Programming Projects online and get instant feedback.

+   1. In Chapter 8 we discussed vectors, which are like arrays that can grow in size. Suppose that vectors were not defined in C++. Define a class called VectorDouble that is like a class for a vector with base type double. Your class VectorDouble will have a private member variable for a dynamic array of doubles. It will also have two member variables of type int: one called max_count for the size of the dynamic array of doubles; and one called count for the number of array positions currently holding values. (max_count is the same as the capacity of a vector; count is the same as the size of a vector.)
+   
+   If you attempt to add an element (a value of type double) to the vector object of the class VectorDouble and there is no more room, then a new dynamic array with twice the capacity of the old dynamic array is created and the values of the old dynamic array are copied to the new dynamic array.