When designing software, it sometimes makes sense to create an object from other objects. For example, suppose you need an object to represent a course that you are taking in college. You decide to create a course class, which will hold the following information:

+   * The course name
+   * The instructor's last name, first name, and office number
+   * The textbook's title, author, and publisher

In addition to the course name, the class will hold items related to the instructor and the textbook. You could put attributes for each of these items in the Course class. However, a good design principle is to separate related items into their own classes. In this example, an Instructor class could be created to hold the instructor-related data and a TextBook class could be created to hold the textbook-related data. Instances of these classes could then be used as attributes in the course class.

Let's take a closer look at how this might be done. To keep things simple, the Instructor class will have only the following functions:

+   * A default constructor that assigns empty strings to the instructor's last name, first name, and office number.
+   * A constructor that accepts arguments for the instructor's last name, first name, and office number
+   * A set function that can be used to set all of the class's attributes
+   * A print function that displays the object's attribute values

The code for the Instructor class is shown here:

# Contents of Instructor.h

```
1 #ifndef INSTRUCTOR
2 #define INSTRUCTOR
3 #include <iostream>
4 #include <cstring>
5 using namespace std;
6
7 // Constants for array sizes
8 const int NAME_SIZE = 51;
9 const int OFFICE_NUM_SIZE = 21;
10
11 // Instructor class
12 class Instructor
13 {
14 private:
15 char lastName[NAME_SIZE]; // Last name
16 char firstName[NAME_SIZE]; // First name
17 char officeNumber[OFFICE_NUM_SIZE]; // Office number
18 public:
19 // The default constructor stores empty strings
20 // in the char arrays.
21 Instructor()
22 { set("", "", ""); }
23
24 // Constructor
25 Instructor(char *lname, char *fname, char *office)
```