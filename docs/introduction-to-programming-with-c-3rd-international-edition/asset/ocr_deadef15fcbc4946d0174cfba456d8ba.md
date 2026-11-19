```
cout << "circle2.getNumberOfObjects() returns "
<< circle2.getNumberOfObjects() << endl;
return 0;
}
```

```
Number of circle objects created: 0
The area of the circle of radius 1 is 3.14159
Number of circle objects created: 1
The area of the circle of radius 5 is 78.5397
Number of circle objects created: 2
The area of the circle of radius 3.3 is 34.2119
circle1.getNumberOfObjects() returns 2
circle2.getNumberOfObjects() returns 2
```

Static variables and functions can be accessed without creating objects. Line 8 displays the number of objects, which is 0, since no objects have been created.

The main function creates two circles, circle1 and circle2 (lines 10, 16). The instance variable radius in circle1 is modified to circle 3.3 (line 22). This change does not affect the instance variable radius in circle2, since these two instance variables are independent. The static variable numberOfObjects becomes 1 after circle1 is created (line 10), and it becomes 2 after circle2 is created (line 16).

You can access static data fields and functions from the instances of the class—e.g., circle1.getNumberOfObjects() in line 27 and circle2.getNumberOfObjects() in line 29. But it is better to access them from the class name—e.g., Circle::getNumberOfObjects() in line 27 and 29 circle1.getNumberOfObjects() and circle2.getNumberOfObjects() could be replaced by Circle::getNumberOfObjects(). This improves readability, because the reader can easily recognize the static function getNumberOfObjects().

> **Tip** Use ClassName::functionName(arguments) to invoke a static function and ClassName::staticVariable to access static variables This improves readability, because the user can easily recognize the static function and data in the class.

> **Tip** How do you decide whether a variable or function should be instance or static? A variable or function that is dependent on a specific instance of the class should be an instance variable or function. A variable or function that is not dependent on a specific instance of the class should be a static variable or function. For example, every circle has its own radius. Radius is dependent on a specific circle. Therefore, radius is an instance variable of the Circle class. Since the getArea function is dependent on a specific circle, it is an instance function. Since numberOfObjects is not dependent on any specific instance, it should be declared static.

+   10.15 A data field and function can be declared as instance or static. What are the criteria for deciding?
+   10.16 Where do you initialize a static data field?
+   10.17 Suppose function f() is static defined in class C and c is an object of the C class. Can you invoke c.f(), C::f(), or c::f()?