![](bbox=[0.05, 0.1, 0.48, 0.2])

Figure 7-20 Output of application in Figure 7-19

So, in summary, in C++ a class's members can be organized in a large number of ways:

+   - A class can contain any number of non-static fields, static fields, non-static functions and static functions, and any of them might be public or not.
+   - A non-class function (like a main() function) can never directly access a class's private fields or functions whether they are static or not.
+   - If you use an object in a non-class function (like a main() function), it can access a class's public fields and functions, whether they are static or non-static.
+   - If you do not use an object in a non-class function, then you can use the class name to access a class's public static fields and functions, but not its instance fields and functions.
+   - If you want to use a class's function to access a static field, then the function must be static.
+   - A non-static function can use a static field, but a static function cannot use a non-static field.

+   **TWO TRUTHS AND A LIE: USING STATIC CLASS MEMBERS**
+   1. If a class has a non-static field, and you instantiate 10 objects, 10 separate fields are stored in memory.
+   2. If a class has a static field, and you instantiate 10 objects, only one copy of the field resides in memory.
+   3. In C++, you must use a static function without an object.
+   
+   This statement is false in C++ You can use a static function with or without an object.

# UNDERSTANDING THE THIS POINTER

When you define a class, you include fields and functions. If the class has two non-static fields and one static field such as the Employee class shown in Figure 7-21, and you then declare two Employee objects (see shading in main() function), you reserve storage for two versions of the non-static fields. However, you store only one version of the static field that every object can use. Figure 7-22 shows how the data fields are stored for the two objects declared in the main() function in Figure 7-21. The clerk and the driver each have their own ID number and payRate, but only one companyIDnum is stored in memory. In the main() function, each object is created and passed to a display() function that accepts an Employee parameter. Figure 7-23 shows the program output.