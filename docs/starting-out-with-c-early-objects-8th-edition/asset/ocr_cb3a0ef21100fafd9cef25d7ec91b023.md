# Program 7-1 (continued)

```
19 int main()
20 {
21     // Define 2 Circle objects
22     Circle circle1,
23         circle2;
24
25     // Call the setRadius function for each circle
26     circle1.setRadius(1);     // This sets circle1's radius to 1.0
27     circle2.setRadius(2.5);   // This sets circle2's radius to 2.5
28
29     // Call the getArea function for each circle and
30     // display the returned result
31     cout << "The area of circle1 is " << circle1.getArea() << endl;
32     cout << "The area of circle2 is " << circle2.getArea() << endl;
33
34     return 0;
35 }
```

# Program Output

The area of circle1 is 3.14
The area of circle2 is 19.625

# Accessors and Mutators

Notice in lines 13 and 16 of Program 7-1 how the class member functions setRadius and getArea use the member variable radius. They do not need to use the dot operator to reference it because member functions of a class can access member variables of the same class like regular variables, without any extra notation. Notice also that the class member function getArea only uses, but does not modify, the member variable radius. A function like this, that uses the value of a class variable but does not change it, is known as an accessor. The function setRadius, on the other hand, modifies the contents of radius. A member function like this, which stores a value in a member variable or changes its value, is known as a mutator. Some programmers refer to mutators as set functions or setter functions because they set the value of a class variable and refer to accessors as get functions or getter functions because they just retrieve or use the value.

# 7.5 Defining Member Functions

CONCEPT: Class member functions can be defined either inside or outside the class declaration.

Class member functions are defined similarly to regular functions. Except for a few special cases we will look at later, they have a function header that includes a return type (which may be void), a function name, and a parameter list (which may possibly be empty). The statements that carry out the actions of the function are contained within a pair of braces that follow the function header.