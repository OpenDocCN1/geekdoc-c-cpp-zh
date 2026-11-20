Constant expressions were added to recent versions of C++ with the constexpr keyword:

```
constexpr int getCentury()
{
    return 100;
}
```

The constant expression must have a non-void return type and return an expression as its contents. The expression returned only can contain literal values, calls to other constant expressions or variables that also have been defined with constexpr.

The following statements define a constant called century and a constant expression called year using the constexpr keyword:

```
const int century = 100;
constexpr year = 2016 + century;
```

The Circle program (Listing 14.4) makes use of a constant expression to represent the value of PI, using it to calculate the area of a circle based on a radius value entered by the user.

# LISTING 14.4 The Full Text of Circle.cpp

```
1: #include <iostream>
2:
3: // get an approximate value of PI
4: constexpr double getPi() {
5:     return (double) 22 / 7;
6: }
7:
8: int main()
9: {
10:     float radius;
11:
12:     std::cout << "Enter the radius of the circle: ";
13:     std::cin >> radius;
14:
15:     // the area equals PI * the radius squared
16:     double area = getPi() * (radius * radius);
17:
18:     std::cout << "\nCircle's area: " << area << std::endl;
19:
20:     return 0;
21: }
```

Here's sample output for the program for a radius of 19:

```
Enter the radius of the circle: 19
Circle's area: 1134.57
```