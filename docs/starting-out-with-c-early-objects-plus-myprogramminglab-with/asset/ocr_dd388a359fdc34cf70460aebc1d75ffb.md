+   10.14
+   ip = new int[500];
+   delete [] ip;
+   
+   10.15
+   A pointer whose value is the address 0
+   
+   10.16
+   char *getname(char *name)
+   {
+       cout << "Enter your name: ";
+       cin.getline(name, 81);
+       return name;
+   }
+   
+   10.17
+   char *getname()
+   {
+       char name[81];
+       cout << "Enter your name: ";
+       cin.getline(name, 81);
+       return name;
+   }
+   
+   10.18
+   Rectangle *rptr;
+   
+   10.19
+   cout << rptr->length << endl << rptr->width << endl;
+   
+   10.20
+   B

# Chapter 11

+   11.1 Each class object (an instance of a class) has its own copy of the class's instance member variables. If a class's member variable is static, however, only one copy of the variable exists in memory. All objects of that class have access to that one variable.
+   
+   11.2 Outside the class declaration
+   
+   11.3 Before
+   
+   11.4 Static member functions cannot access instance members unless they explicitly specify an object of the class.
+   
+   11.5 You can call a static member function before any instances of the class have been created.
+   
+   11.6 No, but it has access to all of class X's members, just as if it were a member.
+   
+   11.7 Class X
+   
+   11.8 Each member of one object is copied to its counterpart in another object of the same class.
+   
+   11.9 When one object is copied to another with the = operator, and when one object is initialized with another object's data
+   
+   11.10 When an object contains a pointer to dynamically allocated memory
+   
+   11.11 When an object is initialized with another object's data, when an object is passed by value as the argument to a function, and when an object is returned by value.
+   
+   11.12 The member function has the same name as the class, has no return type, and has a single reference parameter to the same type as the class.
+   
+   11.13 It performs memberwise assignment.