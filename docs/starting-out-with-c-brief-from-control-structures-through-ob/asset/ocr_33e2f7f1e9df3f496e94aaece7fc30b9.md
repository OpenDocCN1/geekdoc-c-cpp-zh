# Program 13-1 (continued)

```
85 // Display the rectangle's data.
86 cout << "Here is the rectangle's data.\n";
87 cout << "Width: " << box.getWidth() << endl;
88 cout << "Length: " << box.getLength() << endl;
89 cout << "Area: " << box.getArea() << endl;
90 return 0;
91 }
92 }
```

# Program Output with Example Input Shown in Bold

```
This program will calculate the area of a
rectangle. What is the width? 10 [Enter]
What is the length? 5 [Enter]
Here is the rectangle's data:
Width: 10
Length: 5
Area: 50
```

The Rectangle class declaration, along with the class's member functions, appears in lines 6 through 62. Inside the main function, in line 70, the following statement creates a Rectangle object named box.

```
Rectangle box;
```

The box object is illustrated in Figure 13-6. Notice that the width and length member variables do not yet hold meaningful values. An object's member variables are not automatically initialized to 0. When an object's member variable is first created, it holds whatever random value happens to exist at the variable's memory location. We commonly refer to such a random value as "garbage."

# Figure 13-6

![](bbox=[0.38, 0.63, 0.6, 0.72])

In lines 75 through 79 the program prompts the user to enter the width and length of a rectangle. The width that is entered is stored in the rectWidth variable, and the length that is entered is stored in the rectLength variable. In line 83 the following statement uses the box object to call the setWidth member function, passing the value of the rectWidth variable as an argument:

```
box.setWidth(rectWidth);
```

This sets box's width member variable to the value in rectWidth. Assuming rectWidth holds the value 10, Figure 13-7 shows the state of the box object after this statement executes.