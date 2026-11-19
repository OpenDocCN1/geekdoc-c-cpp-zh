```
21 {
22 cout << setw(35) << left << "Radius" << setw(8) << "Area" << endl;
23 for (int i = 0; i < size; i++)
24 {
25 cout << setw(35) << left << circleArray[i].getRadius()
26 << setw(8) << circleArray[i].getArea() << endl;
27 }
28
29 cout << "---------------------------------------------------" << endl;
30
31 // Compute and display the result
32 cout << setw(35) << left << "The total area of circles is"
33 << setw(8) << sum(circleArray, size) << endl;
34 }
35
36 int main()
37 {
38 const int SIZE = 10;
39
40 // Create a Circle object with radius 1
41 Circle circleArray[SIZE]; create array
42
43 for (int i = 0; i < SIZE; i++)
44 {
45 circleArray[i].setRadius(i + 1); new radius
46 }
47
48 printCircleArray(circleArray, SIZE); pass array
49
50 return 0;
51 }
```

| Radius | Area |
|---|---|
| 1 | 3.14159 |
| 2 | 12.5664 |
| 3 | 28.2743 |
| 4 | 50.2654 |
| 5 | 78.5397 |
| 6 | 113.097 |
| 7 | 153.938 |
| 8 | 201.062 |
| 9 | 254.469 |
| 10 | 314.159 |
| | |
| The total area of circles is | 1209.51 |

![](bbox=[0.755, 0.545, 0.805, 0.585])

The program creates an array of ten Circle objects (line 41). Two Circle classes were introduced in Chapter 9. This example uses the Circle class defined in Listing 9.9 (line 3). Each object element in the array is created using the Circle's no-arg constructor. A new radius for each circle is set in lines 43-46. circleArray[j] refers to a Circle object in the array. circleArray[j].setRadius(i + 1) sets a new radius in the Circle object (line 45). The array is passed to the printCircleArray function, which displays the radius and area of each circle and the total area of the circles (line 48).

The sum of the areas of the circle is computed using the sum function (line 33), which takes the array of Circle objects as the argument and returns a double value for the total area.