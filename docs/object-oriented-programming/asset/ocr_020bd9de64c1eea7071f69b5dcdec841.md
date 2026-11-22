# Floating Point Types

You already know that floating point numbers are represented by the float and double datatypes. These datatypes are used to represent numbers along with decimal values. The datatypes can also have an exponent, which means 10 to the power of any number. For example, 2e2 = 2 x 10 ^ 2, where e represents 10, that is, an exponent. The exponent in the float datatype can have the maximum value of 10 ^ 38 while exponent in the double datatype can have a value of 10 ^ 308. The difference between the float and double datatypes is that the float datatype can represent a maximum of 7 digits (single precision) after the decimal, while the double datatype can represent 15 digits (double precision). Table 4 lists the characteristics of the float and double datatypes:

| Datatype | Representation | Width (bytes) | Range |
|---|---|---|---|
| float | Single precision floating point number | 4 | 3.4e +/- 38 |
| double | Double precision floating point number | 8 | 1.7e +/- /308 |

The following code snippet shows the declaration of the floating point type variable:

```
float x=3.458f;
```

In the preceding code snippet, a float type variable, x, is declared and initialized. In the same way, you can declare double type variables, as shown in the following code snippet:

```
double x, y;
```

In the preceding code snippet, the x and y variables are of the double type.

After discussing float and double datatypes, let's create a simple program to display the value of the float type variable. Listing 3 shows the declaration of the float type variable in the FloatEx.cpp file (you can find the FloatEx.cpp file on the CD in the code/chapter2 folder):

# Listing 3: Displaying the Value of the float Type Variable

```
#include <iostream.h>
int main()
{
 float num1 = 10.5;
 cout << "The value of the num1 float type variable is:" <<num1;
 return 0;
}
```

Output:

The value of the num1 float type variable is:10.5

In Listing 3, the num1 float type variable is declared and assigned the value 10.5.

Now, let's discuss the boolean datatype.