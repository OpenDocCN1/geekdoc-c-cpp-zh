+   - The local static objects have their life throughout the duration of the program execution and have scope within the function in which they are declared.
+   - The global static objects have their scope from the point of their declaration till the end of the source program file and their lifetime is the entire duration of the underlying program execution, which is similar to that of local static objects.
+   - A const object is read-only. It can not be altered. A const object can invoke const member functions only.
+   - The keyword this used in a member function of a class gives the address of the object which invokes the function.
+   - The member function calls can also be nested, if required.
+   - We are permitted to define classes within functions also. These classes are called local classes.
+   - One class can be defined within the body of another class. This is referred to as nesting of classes. The class which contains another class is called outer class and the class which is contained in the outer class is called inner class.
+   - To declare the objects of the inner class, outer class name should also be used and, hence, the outer class is also called qualifier class.
+   - We can even have pointers to objects and access the members of the objects through the pointers indirectly.
+   - The concept of pointers to objects enables us to have objects dynamically allocated and deallocated with the use of the operators new and delete respectively.
+   - The potential danger of using pointers to objects is that we are permitted to access even the private members of a class through the pointers indirectly, which is against the very philosophy of object-oriented programming.
+   - We can even have pointers to the member functions of a class and the member functions can be invoked through the pointers.
+   - Constructors of a class can be explicitly called. When they are called explicitly, on their execution do create objects. These objects are called anonymous objects.

# REVIEW QUESTIONS

+   13.1 Define a class.
+   13.2 What is an object?
+   13.3 Why do we use private, public access specifiers?
+   13.4 Write the general syntax of defining a class.
+   13.5 Mention the differences between structure and class.
+   13.6 What is Data Hiding?
+   13.7 Can we pass objects of a class to a member function? Explain with an example.
+   13.8 Can we return an object from a function? Explain with an example.
+   13.9 What is the significance of static member data? Give an example of its usage.
+   13.10 Static member data are also called class variables. Why?
+   13.11 Why do we use a static member function? How do we invoke it?