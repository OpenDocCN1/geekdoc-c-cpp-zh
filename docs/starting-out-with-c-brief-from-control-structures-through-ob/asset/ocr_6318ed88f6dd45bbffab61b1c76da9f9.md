# True or False

+   51. T F Private members must be declared before public members.
+   52. T F Class members are private by default.
+   53. T F Members of a struct are private by default.
+   54. T F Classes and structures in C++ are very similar.
+   55. T F All private members of a class must be declared together.
+   56. T F All public members of a class must be declared together.
+   57. T F It is legal to define a pointer to a class object.
+   58. T F You can use the new operator to dynamically allocate an instance of a class.
+   59. T F A private member function may be called from a statement outside the class, as long as the statement is in the same program as the class declaration.
+   60. T F Constructors do not have to have the same name as the class.
+   61. T F Constructors may not have a return type.
+   62. T F Constructors cannot take arguments.
+   63. T F Destructors cannot take arguments.
+   64. T F Destructors may return a value.
+   65. T F Constructors may have default arguments.
+   66. T F Member functions may be overloaded.
+   67. T F Constructors may not be overloaded.
+   68. T F A class may not have a constructor with no parameter list, and a constructor whose arguments all have default values.
+   69. T F A class may only have one destructor.
+   70. T F When an array of objects is defined, the constructor is only called for the first element.
+   71. T F To find the classes needed for an object-oriented application, you identify all of the verbs in a description of the problem domain.
+   72. T F A class's responsibilities are the things the class is responsible for knowing, and actions the class must perform.

# Find the Errors

Each of the following class declarations or programs contain errors. Find as many as possible.

```
73. class Circle:
{
private
    double centerX;
    double centerY;
    double radius;
public
    setCenter(double, double);
    setRadius(double);
}
```