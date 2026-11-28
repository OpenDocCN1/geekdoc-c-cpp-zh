# Program 7-3 (continued)

```
71 /**********************************************************************
72 * Rectangle::getArea *
73 * This function calculates and returns the area of the rectangle. *
74 ************************************************************************/
75 double Rectangle::getArea()
76 {
77 return length * width;
78 }
79
80 /**********************************************************************
81 * main *
82 ************************************************************************/
83 int main()
84 {
85 Rectangle box; // Declare a Rectangle object
86 double boxLength, boxWidth;
87
88 // Get box length and width
89 cout << "This program will calculate the area of a rectangle.\n";
90 cout << "What is the length? ";
91 cin >> boxLength;
92 cout << "What is the width? ";
93 cin >> boxWidth;
94
95 // Call member functions to set box dimensions
96 box.setLength(boxLength);
97 box.setWidth(boxWidth);
98
99 // Call member functions to get box information to display
100 cout << "\nHere is the rectangle's data:\n";
101 cout << "Length : " << box.getLength() << endl;
102 cout << "Width : " << box.getWidth() << endl;
103 cout << "Area : " << box.getArea() << endl;
104 return 0;
105 }
```

# Program Output with Example Input Shown in Bold

This program will calculate the area of a rectangle.
What is the length? 3[Enter]
What is the width? -1[Enter]
Invalid width. Using a default value of 1.0
Here is the rectangle's data:
Length : 1
Width : 1
Area : 1

# Program Output with Different Example Input Shown in Bold

This program will calculate the area of a rectangle.
What is the length? 10.1[Enter]
What is the width? 5[Enter]
Here is the rectangle's data:
Length : 10.1
Width : 5
Area : 50.5