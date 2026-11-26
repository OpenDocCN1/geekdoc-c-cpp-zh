
Do you wish to calculate circumference (y/n)? n

### Analysis

The function QueryAndCalculate() contains multiple return statements: one at Line 17 and one at Line 20. If the user presses y for calculating circumference, the program quits by using the return statement. For all other values, it continues with calculating the circumference and then returning.

### Caution

Use multiple returns in a function with caution. It is a lot easier to understand and follow a function that starts at the top and returns at the bottom than one that returns at multiple points in between.

In Listing 7.6, use of multiple returns could be avoided simply by changing the if condition to testing for 'y', for yes:

```
if (calcCircum == 'y')
cout << "Circumference: " << 2*Pi*radius << endl;
```

## Using Functions to Work with Different Forms of Data

Functions don't restrict you to passing values one at a time; you can pass an array of values to a function. You can create two functions with the same name and return value but different parameters. You can program a function such that its parameters are not created and destroyed within the function call; instead, you use references that are valid even after the function has exited in order to manipulate more data or parameters in a function call. In this section, you'll learn about passing arrays to functions, function overloading, and passing arguments by reference to functions.

## Overloading Functions

Functions with the same name and return type but with different parameters or sets of parameters are called overloaded functions. Overloaded functions can be quite useful in applications where a function with a particular name that produces a certain type of output might need to be invoked with different sets of parameters. Say you need to write an application that computes the area of a circle and the area of a cylinder. The function that computes the area of a circle needs a parameter: the radius. The other function that computes the area of the cylinder needs the height of the cylinder in addition to the radius of the cylinder. Both functions need to return data of the same type, containing the area. C++ enables you to define two overloaded functions, both called Area, both returning double, but one that takes only the radius as input and another that takes the height and the radius as input parameters. See Listing 7.7.

### Input

### Listing 7.7 Using an Overloaded Function to Calculate the Area of a Circle or a Cylinder

```cpp
0: #include <iostream>
1: using namespace std;
2:
3: const double Pi = 3.14159265;
4: double Area(double radius); // for circle
5: double Area(double radius, double height); // for cylinder
6:
7: int main()
8: {
9:     cout << "Enter z for Cylinder, c for Circle: ";
10:     char userSelection = 'z';
11:     cin >> userSelection;
12:
13:     cout << "Enter radius: ";
14:     double radius = 0;
15:     cin >> radius;
16:
17:     if (userSelection == 'z')
18:     {
19:         cout << "Enter height: ";
20:         double height = 0;
21:         cin >> height;
22:
23:         // Invoke overloaded variant of Area for cylinder
24:         cout << "Area of cylinder is: " << Area (radius, height) << endl;
25:     }
26:     else
27:         cout << "Area of cylinder is: " << Area (radius) << endl;
28:     return 0;
29: }
30: // for circle
31: double Area(double radius)
32: {
33:     return Pi * radius * radius;
34: }
35: // overloaded for cylinder
36: double Area(double radius, double height)
41: {
42: // reuse the area of circle
43: return 2 * Area (radius) + 2 * Pi * radius * height;
44: }
```

### Output

First run:

Enter z for Cylinder, c for Circle: z
Enter radius: 2
Enter height: 5
Area of cylinder is: 87.9646

Next run:

Enter z for Cylinder, c for Circle: c
Enter radius: 1
Area of cylinder is: 3.14159

### Analysis

Lines 5 and 6 declare the prototype for the overloaded forms of Area(): The first overloaded variant accepts a single parameter: the radius of a circle. The next one accepts two parameters: the radius and height of a cylinder. The function is called overloaded because there are two prototypes with the same name, Area(), with the same return types, double; and different sets of parameters. The definitions of the overloaded functions are in Lines 34 through 44, where the two functions determine the area of a circle given the radius and the area of a cylinder given the radius and height, respectively. Interestingly, as the area of a cylinder is composed of the area of the two circles it contains (one on top and the other on the bottom) in addition to the area of the sides, the overloaded version for the cylinder is able to reuse Area() for the circle, as shown in Line 43.

## Passing an Array of Values to a Function

A function that displays an integer can be represented like this:

```
void DisplayInteger(int Number);
```

A function that can display an array of integers uses slightly different format:

```
void DisplayIntegers(int[] numbers, int Length);
```

The first parameter tells the function that the data being entered is an array, and the second parameter supplies the length of the array, such that you can use the array without crossing its boundaries. See Listing 7.8.

### Input

### Listing 7.8 Function That Takes an Array as a Parameter

```cpp
0: #include <iostream>
1: using namespace std;
2:
3: void DisplayArray(int numbers[], int length)
4: {
5:     for (int index = 0; index < length; ++index)
6:         cout << numbers[index] << " ";
7:
8:     cout << endl;
9: }
10:
11: void DisplayArray(char characters[], int length)
12: {
13:     for (int index = 0; index < length; ++index)
14:         cout << characters[index] << " ";
15:
16:     cout << endl;
17: }
18:
19: int main()
20: {
21:     int myNums[4] = {24, 58, -1, 245};
22:     DisplayArray(myNums, 4);
23:
24:     char myStatement[7] = {'H', 'e', 'l', 'l', 'o', '!', '\0'};
25:     DisplayArray(myStatement, 7);
26:
27:     return 0;
28: }
```

### Output

24 58 -1 245
H e l l o !

### Analysis

There are two overloaded functions called `DisplayArray()` here: one that displays the contents of elements in an array of integers and another that displays the contents of an array of characters. In Lines 22 and 25, the two functions are invoked using an array of integers and an array of characters, respectively, as input. Note that in declaring and initializing the array of characters in Line 24, you have intentionally included the null character—as a best practice and a good habit—even though the array is not used as a string in a cout statement or the like (cout << characters) in this application.

## Passing Arguments by Reference

Take another look at the function in Listing 7.1 that computes the area of a circle given the radius:

```cpp
// Function definitions (implementations)
double Area(double radius)
{
    return Pi * radius * radius;
}
```

Here, the parameter radius contains a value that is copied into it when the function is invoked in main():

```cpp
// Call function "Area"
cout << "Area is: " << Area(radius) << endl;
```

This means that the variable radius in main() is unaffected by the function call, as Area() works on a copy of the value that radius contains, held in radius. There are cases where you might need a function to work on a variable that modifies a value that is available outside the function, too, such as in the calling function. In such cases, you declare a parameter that takes an argument by reference. A form of the function Area() that computes and returns the area as a parameter by reference looks like this:

```cpp
// output parameter 'result' by reference
void Area(double radius, double& result)
{
    result = Pi * radius * radius;
}
```

Note that Area(), in this form takes two parameters. Don't miss the ampersand (&) next to the second parameter, result. This sign indicates to the compiler that the second argument should not be copied to the function; instead, it is a reference to the variable being passed. The return type has changed to void as the function no longer supplies the area computed as a return value; rather, it supplies the area as an output parameter by reference. Returning values by references is demonstrated in Listing 7.9, which computes the area of a circle.

### Input

### Listing 7.9 Fetching the Area of a Circle as a Reference Parameter and Not as a Return Value

```cpp
0: #include <iostream>
1: using namespace std;
2:
```
