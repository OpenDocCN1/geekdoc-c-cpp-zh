# WORKED EXAMPLE 5.3 Calculating a Course Grade

This Worked Example uses stepwise refinement to solve the problem of converting a set of letter grades into an average grade for a course.

![](bbox=[0.07, 0.12, 0.2, 0.2])

![](bbox=[0.65, 0.1, 0.89, 0.2])

# 5.8 Variable Scope and Global Variables

The scope of a variable is the part of the program in which it is visible.

It is possible to define the same variable name more than once in a program. When the variable name is used, you need to know to which definition it belongs. In this section, we discuss the rules for dealing with multiple definitions of the same name.

A variable that is defined within a function is visible from the point at which it is defined until the end of the block in which it was defined. This area is called the scope of the variable.

Consider the volume variables in the following example:

```
```cpp
double cube_volume(double side_length)
{
   double volume = side_length * side_length * side_length;
   return volume;
}
```
```

```
```cpp
int main()
{
   double volume = cube_volume(2);
   cout << volume << endl;
   return 0;
}
```
```

Each volume variable is defined in a separate function, and their scopes do not overlap.

![](bbox=[0.14, 0.73, 0.89, 0.88])

In the same way that there can be a street named 'Main Street' in different cities, a C++ program can have multiple variables with the same name.