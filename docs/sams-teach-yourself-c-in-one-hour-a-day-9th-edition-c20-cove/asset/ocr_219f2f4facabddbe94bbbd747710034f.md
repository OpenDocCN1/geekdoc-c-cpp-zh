specify at least two parameters in the parameter list within the function declaration. You do this by separating a pair of individual parameters with a comma, as shown in Listing 7.2.

# Input

# Listing 7.2 Function That Accepts Two Parameters to Compute the Surface Area of a Cylinder

```
0: #include <iostream>
1: using namespace std;
2:
3: const double Pi = 3.14159265;
4:
5: // Declaration contains two parameters
6: double SurfaceArea(double radius, double height);
7:
8: int main()
9: {
10: cout << "Enter the radius of the cylinder: ";
11: double radius = 0;
12: cin >> radius;
13: cout << "Enter the height of the cylinder: ";
14: double height = 0;
15: cin >> height;
16:
17: cout << "Surface area: " << SurfaceArea(radius, height) << endl;
18:
19: return 0;
20: }
21:
22: double SurfaceArea(double radius, double height)
23: {
24: double area = 2 * Pi * radius * radius + 2 * Pi * radius * height;
25: return area;
26: }
```

# Output

Enter the radius of the cylinder: 3
Enter the height of the cylinder: 6.5
Surface Area: 179.071

# Analysis

Line 6 contains the declaration of the function SurfaceArea() with two parameters, radius and height, both of type double, separated by a comma. Lines 22 through 26 show the