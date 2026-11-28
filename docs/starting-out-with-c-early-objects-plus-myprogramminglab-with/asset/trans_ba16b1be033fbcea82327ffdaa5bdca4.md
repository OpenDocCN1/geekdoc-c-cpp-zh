

## 程序 15-6（续）

```
51 //***************************************************************
52 // Encryption function uses the virtual transform *
53 // member function to transform individual characters. *
54 //***************************************************************
55 void Encryption::encrypt()
56 {
57 char ch;
58 char transCh;
59 inFile.get(ch);
60 while (!inFile.fail())
61 {
62 transCh = transform(ch);
63 outFile.put(transCh);
64 inFile.get(ch);
65 }
66 }
67
68 // The subclass simply overrides the virtual
69 // transformation function.
70 class SimpleEncryption : public Encryption
71 {
72 public:
73 char transform(char ch) const
74 {
75 return ch + 1;
76 }
77
78 SimpleEncryption(char *inFileName, char *outFileName)
79 : Encryption(inFileName, outFileName)
80 {
81 }
82 };
83
84 int main()
85 {
86 char inFileName[80], outFileName[80];
87 cout << "Enter name of file to encrypt: ";
88 cin >> inFileName;
89 cout << "Enter name of file to receive "
90 << " the encrypted text: ";
91 cin >> outFileName;
92 SimpleEncryption obfuscate(inFileName, outFileName);
93 obfuscate.encrypt();
94 return 0;
```

## 15.6 将所有内容整合在一起：让我们移动它

视频游戏程序员通常需要维护一组图形，这些图形同时在屏幕上的各个方向移动。让我们为这个问题的简化版本设计一个解决方案。我们将维护一组几何图形，并同时对这些图形进行动画处理。用于直接访问屏幕和管理计时器的函数是 Microsoft Windows 特有的，但所使用的原理非常通用，适用于所有操作系统。

我们从一个类开始，该类表示能够向八个不同方向移动的形状，每个方向由一对整数 (X, Y) 坐标指定。向上或向下的运动由 Y 分量为 ±1 表示，同样，向左或向右的运动由 X 分量为 ±1 表示。X 或 Y 坐标为 0 表示该方向没有运动。因此，(X, Y) 为 (0, 1) 表示向上直线运动，(-1, 0) 表示向左运动，(1, 1) 表示同时向下和向右的运动。Shape 类可见于 ShapeAnimator.h 文件的第 13–23 行。

Shape 类具有一个纯虚函数 move()。这是因为形状是通过在当前位置擦除它并在新位置重新绘制它来移动的，如果不知道形状的类型，就无法知道如何绘制形状。

我们用于表示不同形状的解决方案将使用五个类：Shape、ComplexShape、SimpleShape、Box 和 Tent。这些类构成了图 15-2 所示的继承层次结构。

![](img/9245f44394d422ccff065269d9e9978e_985_0.png)

SimpleShape 类表示可以在指定位置以指定颜色绘制的对象。因此，它具有表示位置和颜色的成员变量以及用于设置和访问这些值的成员函数。SimpleShape 类出现在 ShapeAnimator.h 文件的第 26–44 行。请注意，SimpleShape 类仍然是抽象的，因为它未为 draw() 方法提供实现。不过，该类确实实现了 move() 方法。这是因为 move() 方法对 SimpleShape 的所有子类的工作方式相同：在当前位置擦除形状，计算其新位置，并在新位置绘制形状。然而，draw() 方法对每个实现它的具体子类的工作方式不同。因为 draw() 是虚函数，move() 方法将始终调用适当版本的 draw()，即使 draw() 的调用是通过指向抽象类 Shape 的指针进行的。

Box 和 Tent 类是继承层次结构顶端的具体类。它们定义特定的具体形状，并实现成员函数 draw()，该函数使用形状的指定颜色在当前位置绘制形状。Box 类通过指定其左上角的位置以及宽度和高度来定义矩形形状。Tent 类定义一个具有水平底边的三角形，其另外两边长度相等，高度为底边长度的一半。Tent 对象通过给出其底边左端点的位置以及底边的长度来指定。例如，底边长度为 5 的帐篷将如下所示：

```
*
***
*****
```

Box 和 Tent 类可见于 ShapeAnimator.h 的第 46–66 行。

ComplexShape 类提供了一种机制，用于将一组简单形状组装成单个形状，该形状可以使用单个命令移动。该类维护一个指向 Shape 对象的指针向量，并通过调用其集合中所有 Shape 对象的 move() 方法来实现其 move() 方法。同样，ComplexShape 具有一个 setDirection() 方法，可用于使其所有组成形状向同一方向移动。该类本身位于 ShapeAnimator.h 文件的第 70–78 行，其 move() 方法在 ShapeAnimator.cpp 文件的第 124–128 行中实现。

## ShapeAnimator.h 的内容

```
1 #include <iostream>
2 #include <string>
3 #include <vector>
4 #include <windows.h>
5 using namespace std;
6
7 // A global constant can be included in more than one cpp file.
8 // This is the handle to the output console.
9 const HANDLE outHandle = GetStdHandle(STD_OUTPUT_HANDLE);
10
11 // A shape has a direction and is able to move in that direction.
12 // The move is a virtual member function
13 class Shape
14 {
15 public:
16 virtual void setDirection(int drow, int dcol) const
17 {dRow = drow; dCol = dcol;}
18 void getDirection(int &drow, int &dcol)
19 {drow = dRow; dcol = dCol;}
20 virtual void move() = 0;
21 private:
22 int dRow, dCol; // Direction of motion
23 };
24
25 // A SimpleShape is drawn at a given position in a specified color
26 class SimpleShape : public Shape
27 {
28 public:
29 virtual void draw() const = 0;
30 void getPosition(int &row, int &col) const
31 {
32 row = rowPos; col = colPos;
33 }
34 void setPosition(int row, int col)
35 {
36 rowPos = row; colPos = col;
37 }
38 void setColor(int c) { color = c; }
39 int getColor() const { return color; }
40 virtual void move();
41 private:
42 int color;
43 int rowPos, colPos;
44 };
45
46 // A Box is a rectangular type of shape
47 class Box : public SimpleShape
48 {
49 public:
50 virtual void draw() const;
51 Box(int rowPos, int colPos, int width, int height);
52 private:
53 int width, height;
54 };
55
56 // A Tent is an isosceles triangle whose horizontal base has a
57 // given length and whose height is half the length of the base
58 // The position of the triangle is the left end point of the base
59 class Tent : public SimpleShape
60 {
61 public:
62 virtual void draw() const;
63 Tent(int baseRowPos, int baseColPos, int baseLength);
64 private:
65 int baseLength;
66 };
67
68 // A ComplexShape is made up of simpler shapes. It is represented
69 // as a vector of pointers to the simpler shapes that make it up
70 class ComplexShape : public Shape
71 {
72 public:
73 ComplexShape(Shape ** shapeCollection, int shapesCount);
74 virtual void move();
75 virtual void setDirection(int dRow, int dCol);
76 private:
77 vector<Shape *> shapes;
78 };
```

## ShapeAnimator.cpp 的内容

```
#include "ShapeAnimator.h"

//***********************************************************
// Moves a simple shape one step by erasing the shape *
// at its current position, changing its position, and then *
// redrawing the shape at its new position. *
//***********************************************************
void SimpleShape::move()
{
    int dRow, dCol; // Direction of motion
    int savedColor = color;
    color = 0; // Drawing in color 0 erases the shape
    draw();
    // Compute the new position for the shape by adding a step in
    // the proper direction to the current position
    getDirection(dRow, dCol);
    rowPos += dRow;
    colPos += dCol;
    // Draw the shape at its new position in its specified color
    color = savedColor;
    draw();
}
//***********************************************************
// Draws a tent at its position *
//***********************************************************
void Tent::draw() const
{
    int rowPos, colPos;
    COORD pos;
    int currentLength = baseLength;
    // Set the color attribute
    SetConsoleTextAttribute(outHandle, getColor());
    getPosition(rowPos, colPos);
    pos.Y = rowPos; pos.X = colPos;
    // Draw the lines that form the tent beginning with
    // the base and moving up toward the point
    for (int r = 0; r < (baseLength + 1)/2; r++)
    {
        SetConsoleCursorPosition(outHandle,pos);
        // Draw a horizontal line of a given length
        for (int k = 0; k < currentLength; k++)
        {
            cout << "*";
        }
        cout << endl;
        pos.Y--;
        pos.X++;
        currentLength -= 2;
    }
    // Restore normal attribute
    SetConsoleTextAttribute(outHandle, 7);
}
```

