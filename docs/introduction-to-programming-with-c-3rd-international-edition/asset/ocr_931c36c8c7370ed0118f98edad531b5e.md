Let's address the second issue first. In order to store the radius, the program needs to declare a symbol called a variable. A variable represents a value stored in the computer's memory. Rather than using x and y as variable names, choose descriptive names: in this case, radius for radius, and area for area. To let the compiler know what radius and area are, specify their data types. That is the kind of the data stored in a variable, whether integer, floating-point number, or something else. This is known as declaring variables. C++ provides simple data types for representing integers, floating-point numbers (i.e., numbers with a decimal point), characters, and Boolean types. These types are known as primitive data types or fundamental types.

Declare radius and area as double-precision floating-point numbers. The program can be expanded as follows:

```
int main()
{
    double radius;
    double area;

    // Step 1: Read in radius

    // Step 2: Compute area

    // Step 3: Display the area
}
```

The program declares radius and area as variables. The reserved word double indicates that radius and area are double-precision floating-point values stored in the computer.

The first step is to prompt the user to designate the circle's radius. You will learn how to prompt the user for information shortly. For now, to learn how variables work, you can assign a fixed value to radius in the program. As you write the code, later, you will modify the program to prompt the user for this value.

The second step is to compute area by assigning the result of the expression radius * radius * 3.14159 to area.

In the final step, the program will display the value of area on the console by using cout << area.

The complete program is shown in Listing 2.1.

# LISTING 2.1 ComputeArea.cpp

```
1 #include <iostream>
2 using namespace std;
3
4 int main()
5 {
6     double radius;
7     double area;
8
9     // Step 1: Read in radius
10    radius = 20;
11
12    // Step 2: Compute area
13    area = radius * radius * 3.14159;
14
15    // Step 3: Display the area
16    cout << "The area is " << area << endl;
17
18    return 0;
19 }
```