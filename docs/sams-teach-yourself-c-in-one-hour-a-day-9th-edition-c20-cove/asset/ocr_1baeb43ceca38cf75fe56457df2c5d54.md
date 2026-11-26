return value of type void; that is, SayHello() doesn't return a value. Consequently, in the function definition in Lines 11 through 14, there is no return statement. Some programmers prefer to insert a syntactic empty return statement at the end:

```
void SayHello()
{
    cout << "Hello World" << endl;
    return; // an empty return
}
```

# Function Parameters with Default Values

In samples thus far, you have assumed the value of pi, fixed it as a constant, and never given the user an opportunity to change it. However, the user may be interested in a less or more accurate reading. How do you program a function that would use a default value of pi of your choosing unless another one is supplied?

One way of solving this problem is to supply an additional parameter in the function Area() for pi and supply a value that you choose as a default one. Such an adaptation of the function Area() from Listing 7.1 would look like the following:

```
double Area(double radius, double pi = 3.14);
```

Note that the second parameter, pi, is assigned the default value 3.14. This second parameter is therefore an optional parameter for the caller. The function Area() can be invoked as if the second parameter didn't exist:

```
Area(radius);
```

In this case, the second parameter defaults to the value 3.14. However, when required, the same function can be invoked using two arguments:

```
Area(radius, 3.14159); // more precise pi
```

Listing 7.4 demonstrates how you can program functions that contain default values for parameters that can be overridden with a user-supplied value, if available and desired.

# Input

# Listing 7.4 Function That Computes the Area of a Circle, Using Pi as a Second Parameter with Default Value 3.14

```
0: #include <iostream>
1: using namespace std;
2:
3: // Function with default argument
4: double Area(double radius, double pi = 3.14);
5:
6: int main()
```