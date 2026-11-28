
## Program 15-8 (continued)

```
10 {
11 protected:
12 ifstream inFile;
13 ofstream outFile;
14 public:
15 Encryption(const string& inFileName,
16 const string& outFileName);
17 virtual ~Encryption();
18 // Pure virtual function
19 virtual char transform(char ch) const = 0;
20 // Do the actual work.
21 virtual void encrypt() final;
22 };
23
24 //******************************************************************
25 // Constructor opens the input and output file. *
26 //******************************************************************
27 Encryption::Encryption(const string& inFileName,
28 const string& outFileName)
29 {
30 inFile.open(inFileName);
31 outFile.open(outFileName);
32 if (!inFile)
33 {
34 cout << "The file " << inFileName
35 << " cannot be opened.";
36 exit(1);
37 }
38 if (!outFile)
39 {
40 cout << "The file " << outFileName
41 << " cannot be opened.";
42 exit(1);
43 }
44 }
45
46 //******************************************************************
47 //Destructor closes files. *
48 //******************************************************************
49 Encryption::~Encryption()
50 {
51 inFile.close();
52 outFile.close();
53 }
54
55 //******************************************************************
56 //Encrypt function uses the virtual transform *
57 //member function to transform individual characters. *
58 //******************************************************************
59 void Encryption::encrypt()
60 {
char ch;
char transCh;
inFile.get(ch);
while (!inFile.fail())
{
    transCh = transform(ch);
    outFile.put(transCh);
    inFile.get(ch);
}
}
// The subclass simply overrides the virtual
// transformation function
class SimpleEncryption : public Encryption
{
public:
    char transform(char ch) const override
    {
        return ch + 1;
    }
SimpleEncryption(const string& inFileName,
                 const string& outFileName)
    : Encryption(inFileName, outFileName)
{
}
};
int main()
{
    string inFileName, outFileName;
    cout << "Enter name of file to encrypt: ";
    cin >> inFileName;
    cout << "Enter the name of file to receive "
         << "the encrypted text: ";
    cin >> outFileName;
    SimpleEncryption obfuscate(inFileName, outFileName);
    obfuscate.encrypt();
    return 0;
}
```

## 15.6 Tying It All Together: Let's Move It

Video game programmers often have to maintain a collection of figures that are simultaneously moving in various directions on the screen. Let's devise a solution to a simplified version of this problem. We will maintain a collection of geometric shapes and simultaneously animate those shapes. The functions used to directly access the screen and manage the timer are peculiar to Microsoft Windows, but the principles used are very general and are applicable to all operating systems.

We begin with a class that represents a shape that is able to move in any of eight different directions, with each direction being specified by a pair of integer (X, Y) coordinates. Upward or downward motion is indicated by a Y component of ±1, and likewise, motion in a left or rightward direction is indicated by an X component of ±1. A value of 0 for an X or Y coordinate indicates lack of motion in that direction. Thus, a value of (0, 1) for (X, Y) indicates motion straight up, a value of (-1, 0) indicates motion to the left, and (1, 1) is motion that is simultaneously downward and to the right. The Shape class can be seen in lines 12–26 of the ShapeAnimator.h file.

The Shape class has a move() function that is pure virtual. This is because a shape is moved by erasing it at its current position and redrawing it at a new position, and it is not possible to know how to draw a shape without knowing what type of shape it is.

Our solution for representing the different shapes will use the five classes Shape, ComplexShape, SimpleShape, Box, and Tent. These classes form the inheritance hierarchy shown in Figure 15-2.

## Figure 15-2

![](img/b0fd593dc94af7459b788a558d2ae110_1011_0.png)

The SimpleShape class represents objects that can be drawn at a given position in a specified color. Accordingly, it has member variables for representing position and color and member functions for setting and accessing those values. The SimpleShape class appears in lines 29–47 of the ShapeAnimator.h file. Notice that the SimpleShape class is still abstract because it provides no implementation for the draw() method. The class does implement the move() method, though. This is because the move() method works the same way for all subclasses of SimpleShape: Erase the shape at its current position, compute its new position, and draw the shape at the new position. The draw() method, however, works differently for each concrete subclass that implements it. Because draw() is virtual, the move() method will always call the appropriate version of draw(), even when the call to draw() is through a pointer to the abstract class Shape.

The Box and Tent classes are the concrete classes at the tip of the inheritance hierarchy. They define a specific concrete shape and implement the member function draw() that draws the shape at its current position using the shape’s specified color. The Box class defines a rectangular shape by specifying the position of its top left-hand corner together with its width and height. The Tent class defines a triangle with a horizontal base whose two other sides are equal in length and whose height is half the length of the base. A Tent object is specified by giving the position of the left end point of its base together with the length of the base. For example, a tent whose base has length 5 would look like this:

```
*
* * *
* * * * *
```

The Box and Tent classes can be seen in Lines 50–69 of ShapeAnimator.h.

The ComplexShape class provides a mechanism for assembling a collection of simple shapes to form a single shape that can be moved using a single command. The class maintains a vector of pointers to Shape objects and implements its move() method by calling the move() methods of all the Shape objects in its collection. Likewise, ComplexShape has a setDirection() method that can be used to cause all of its constituent shapes to move in the same direction. The class itself is found in lines 73–80 of the ShapeAnimator.h file, and its move() method is implemented in lines 128–132 of ShapeAnimator.cpp.

## Contents of ShapeAnimator.h

```
1 #include <iostream>
2 #include <string>
3 #include <vector>
4 #include <memory>
5 #include <windows.h>
6 using namespace std;
7
8 const HANDLE outHandle = GetStdHandle(STD_OUTPUT_HANDLE);
9
10 // A shape has a direction and is able to move in that direction.
11 // The move is a virtual member function.
12 class Shape
13 {
14 public:
15 void setDirection(int drow, int dcol)
16 {
17 dRow = drow; dCol = dcol;
18 }
19 void getDirection(int &drow, int &dcol) const
20 {
21 drow = dRow; dcol = dCol;
22 }
23 virtual void move() = 0;
24 private:
25 int dCol, dRow; // Direction of motion
26 };
27
28 // A SimpleShape is drawn at a given position in a specified color
29 class SimpleShape : public Shape
30 {
31 public:
32 virtual void draw() const = 0;
33 void getPosition(int &row, int &col) const
34 {
35 row = rowPos; col = colPos;
36 }
37 void setPosition(int row, int col)
38 {
39 rowPos = row; colPos = col;
40 }
41 void setColor(int c) { color = c; }
42 int getColor() const { return color; }
43 virtual void move() override;
44 private:
45 int color;
46 int rowPos, colPos;
47 };
48
49 // A Box is a rectangular type of shape
50 class Box : public SimpleShape
51 {
52 public:
53     virtual void draw() const override;
54     Box(int rowPos, int colPos, int width, int height);
55 private:
56     int width, height;
57 };
58
59 // A Tent is an isosceles triangle whose horizontal base has a
60 // given length and whose height is half the length of the base.
61 // The position of the triangle is the left endpoint of the base
62 class Tent : public SimpleShape
63 {
64 public:
65     virtual void draw() const override;
66     Tent(int baseRowPos, int baseColPos, int length);
67 private:
68     int length;
69 };
70
71 // A ComplexShape is made up of simpler shapes. It is represented
72 // as a vector of pointers to the simpler shapes that make it up
73 class ComplexShape : public Shape
74 {
75 public:
76     ComplexShape(const vector<shared_ptr<Shape>>& shapeCollection);
77     virtual void move() override;
78 private:
79     vector<shared_ptr<Shape>> shapes;
80 };
```

## Contents of ShapeAnimator.cpp

```
1 #include "ShapeAnimator.h"
2
3 //********************************************************************
4 // Moves a simple shape one step by erasing the shape *
5 // at its current position, changing its position, and then *
6 // redrawing the shape at its new position. *
7 //********************************************************************
8
9 void SimpleShape::move()
10 {
11     int dRow, dCol; // Direction of motion
12     int savedColor = color;
13     color = 0; // Drawing in color 0 erases the shape
14     draw();
15     // Compute the new position for the shape by adding a step in
16     // the proper direction to the current position
17     getDirection(dRow, dCol);
18     rowPos += dRow;
19     colPos += dCol;
20     // Draw the shape at its new position in its specified color
21     color = savedColor;
```
