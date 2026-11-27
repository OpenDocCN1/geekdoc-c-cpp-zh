> NOTE: You have already experienced the behavior of an overloaded operator. The / operator performs two types of division: floating point and integer. If one of the / operator's operands is a floating point type, the result will be a floating point value. If both of the / operator's operands are integers, however, a different behavior occurs: the result is an integer and any fractional part is thrown away.

# Overloading the = Operator

Although copy constructors solve the initialization problems inherent with objects containing pointer members, they do not work with simple assignment statements. Copy constructors are just that--constructors. They are only invoked when an object is created. Statements like the following still perform memberwise assignment:

```
person2 = person1;
```

In order to change the way the assignment operator works, it must be overloaded. Operator overloading permits you to redefine an existing operator's behavior when used with a class object.

C++ allows a class to have special member functions called operator functions. If you wish to redefine the way a particular operator works with an object, you define a function for that operator. The Operator function is then executed any time the operator is used with an object of that class. For example, the following version of the PersonInfo class overloads the = operator. (This file is stored in the Student Source Code Folder Chapter 14\\PersonInfo Version 3.)

# Contents of PersonInfo.h (Version 3)

```
1 #include <cstring>
2
3 class PersonInfo
4 {
5 private:
6 char *name;
7 int age;
8
9 public:
10 // Constructor
11 PersonInfo(char *n, int a)
12 {
13 name = new char[strlen(n) + 1];
14 strcpy(name, n);
15 age = a;
16 }
17 // Copy Constructor
18 PersonInfo(const PersonInfo &obj)
19 {
20 name = new char[strlen(obj.name) + 1];
21 strcpy(name, obj.name);
22 age = obj.age;
23 }
24 // Destructor
25 ~PersonInfo()
26 { delete [] name; }
```