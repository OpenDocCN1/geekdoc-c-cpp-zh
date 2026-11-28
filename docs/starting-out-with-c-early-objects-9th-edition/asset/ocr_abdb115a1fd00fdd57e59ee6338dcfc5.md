```
Program 5-9
(continued)

43 Sleep(75);
44 cS->move();
45 }
46 // Continue moving the box by itself
47 for (int k = 0; k < 36; k++)
48 {
49 Sleep(75);
50 box->move();
51 }
52 return 0;
53 }
```

# Review Questions and Exercises

# Fill-In-the-Blank

+   1. A class that cannot be instantiated is a(n) ______.
+   2. A member function of a class that is not implemented is called a(n) ______ function.
+   3. A class with at least one pure virtual member function is called a(n) ______ class.
+   4. In order to use dynamic binding, a member function of a class needs to be declared as a(n) ______ function.
+   5. Static binding takes place at ______ time.
+   6. Dynamic binding takes place at ______ time.
+   7. The ability of code to execute differently depending on the type of data is called ______.
+   8. A base class pointer needs a(n) ______ to be assigned to a derived class pointer.
+   9. The is-a relation between classes is best implemented using the mechanism of class ______.
+   10. The has-a relation between classes is best implemented using the mechanism of class ______.
+   11. If every C1 class object can be used as a C2 class object, the relationship between the two classes should be implemented using ______.
+   12. A collection of abstract classes defining an application in skeletal form is called a(n) ______.
+   13. The keyword ______ prevents a virtual member function from being overridden.
+   14. To have the compiler check that a virtual member function in a subclass overrides a virtual member function in the superclass, you should use the keyword ______ after the function declaration.