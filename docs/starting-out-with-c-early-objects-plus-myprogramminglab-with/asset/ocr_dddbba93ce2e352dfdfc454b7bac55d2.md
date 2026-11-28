# Figure 3-4

![](bbox=[0.295, 0.135, 0.685, 0.195])

There are some guidelines that should be followed when the pow function is used. First, the program must include the cmath header file. Second, at least the first of the two arguments you pass to the function, if not both, should be a double. Third, because the pow function returns a double value, any variable that value is assigned to should also be a double. For example, in the following statement the variable area should be defined as a double.

```
area = pow(4.0, 2);
```

Program 3-6 solves a simple algebraic problem. It asks the user to enter the radius of a circle and then calculates the area of the circle. The formula is

Area = πr²

which is expressed in the program as

```
area = 3.14159 * pow(radius, 2);
```

# Program 3-6

```
1 // This program calculates the area of a circle. The formula for the
2 // area of a circle is PI times the radius squared. PI is 3.14159.
3 #include <iostream>
4 #include <cmath> // Needed for the pow function
5 using namespace std;
6
7 int main()
8 {
9 double area, radius;
10
11 cout << "This program calculates the area of a circle.\n";
12
13 // Get the radius
14 cout << "What is the radius of the circle? ";
15 cin >> radius;
16
17 // Compute and display the area
18 area = 3.14159 * pow(radius, 2);
19 cout << "The area is " << area << endl;
20 return 0;
21 }
```

> Program Output with Example Input Shown in Bold
> This program calculates the area of a circle.
> What is the radius of the circle? 10[Enter]
> The area is 314.159