# # 14.7 Aggregation

**CONCEPT:** Aggregation occurs when a class contains an instance of another class.

VideoNote
Class Aggregation

In real life, objects are frequently made of other objects. A house, for example, is made of door objects, window objects, wall objects, and much more. It is the combination of all these objects that makes a house object.

When designing software, it sometimes makes sense to create an object from other objects. For example, suppose you need an object to represent a course that you are taking in college. You decide to create a Course class, which will hold the following information:

+   - The course name
+   - The instructor's last name, first name, and office number
+   - The textbook's title, author, and publisher

In addition to the course name, the class will hold items related to the instructor and the textbook. You could put attributes for each of these items in the course class. However, a good design principle is to separate related items into their own classes. In this example, an Instructor class could be created to hold the instructor-related data and a TextBook class could be created to hold the textbook-related data. Instances of these classes could then be used as attributes in the Course class.

Let's take a closer look at how this might be done. To keep things simple, the Instructor class will have only the following functions:

+   - A default constructor that assigns empty strings to the instructor's last name, first name, and office number.
+   - A constructor that accepts arguments for the instructor's last name, first name, and office number
+   - A set function that can be used to set all of the class's attributes
+   - A print function that displays the object's attribute values

The code for the Instructor class is shown here:

# ## Contents of Instructor. h

```
```cpp
1 #ifndef INSTRUCTOR
2 #define INSTRUCTOR
3 #include <iostream>
4 #include <string>
5 using namespace std;
6
7 // Instructor class
8 class Instructor
9 {
10 private:
11 string lastName; // Last name
12 string firstName; // First name
13 string officeNumber; // Office number
14 public:
15 // The default constructor stores empty strings
16 // in the string objects.
```
```