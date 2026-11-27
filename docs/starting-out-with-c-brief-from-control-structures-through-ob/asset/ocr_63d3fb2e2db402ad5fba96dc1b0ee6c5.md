# Program 3-2

```
1 // This program asks the user to enter the length and width of
2 // a rectangle. It calculates the rectangle's area and displays
3 // the value on the screen.
4 #include <iostream>
5 using namespace std;
6
7 int main()
8 {
9     int length, width, area;
10
11     cout << "This program calculates the area of a ";
12     cout << "rectangle.\n";
13     cout << "Enter the length and width of the rectangle ";
14     cout << "separated by a space.\n";
15     cin >> length >> width;
16     area = length * width;
17     cout << "The area of the rectangle is " << area << endl;
18     return 0;
19 }
```

# Program Output with Example Input Shown in Bold

```
This program calculates the area of a rectangle.
Enter the length and width of the rectangle separated by a space.
10 20 [Enter]
The area of the rectangle is 200
```

In the example output, the user entered 10 and 20, so 10 is stored in length and 20 is stored in width.

Notice the user separates the numbers by spaces as they are entered. This is how cin knows where each number begins and ends. It doesn't matter how many spaces are entered between the individual numbers. For example, the user could have entered 10 20

![](bbox=[0.13, 0.675, 0.17, 0.705])

NOTE: The [Enter] key is pressed after the last number is entered.

cin will also read multiple values of different data types. This is shown in Program 3-3.

# Program 3-3

```
1 // This program demonstrates how cin can read multiple values
2 // of different data types.
3 #include <iostream>
4 using namespace std;
5
```