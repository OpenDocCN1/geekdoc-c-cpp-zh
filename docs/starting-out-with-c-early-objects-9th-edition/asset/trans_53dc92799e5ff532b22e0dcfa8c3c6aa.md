

## 程序 15-8（续）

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

## 15.6 汇总：让我们移动它

视频游戏程序员通常需要维护一组图形，这些图形同时在屏幕上的各个方向移动。让我们为这个问题的简化版本设计一个解决方案。我们将维护一组几何图形，并同时对这些图形进行动画处理。用于直接访问屏幕和管理计时器的函数特定于 Microsoft Windows，但所使用的原理非常通用，适用于所有操作系统。

我们从一个表示能够向八个不同方向移动的图形的类开始，每个方向由一对整数 (X, Y) 坐标指定。向上或向下的运动由 Y 分量为 ±1 指示，同样，向左或向右的运动由 X 分量为 ±1 指示。X 或 Y 坐标为 0 表示该方向没有运动。因此，(X, Y) 为 (0, 1) 表示向上直线运动，(-1, 0) 表示向左运动，(1, 1) 表示同时向下和向右的运动。Shape 类可以在 ShapeAnimator.h 文件的第 12–26 行中看到。

Shape 类具有一个纯虚函数 move()。这是因为图形是通过在当前位置擦除它并在新位置重新绘制它来移动的，如果不知道图形的类型，就无法知道如何绘制图形。

我们用于表示不同图形的解决方案将使用五个类：Shape、ComplexShape、SimpleShape、Box 和 Tent。这些类构成了图 15-2 所示的继承层次结构。

## 图 15-2

![](img/b0fd593dc94af7459b788a558d2ae110_1011_0.png)

SimpleShape 类表示可以在指定位置以指定颜色绘制的对象。因此，它具有表示位置和颜色的成员变量以及用于设置和访问这些值的成员函数。SimpleShape 类出现在 ShapeAnimator.h 文件的第 29–47 行中。请注意，SimpleShape 类仍然是抽象的，因为它没有为 draw() 方法提供实现。不过，该类确实实现了 move() 方法。这是因为 move() 方法对 SimpleShape 的所有子类的工作方式相同：在当前位置擦除图形，计算其新位置，并在新位置绘制图形。然而，draw() 方法对实现它的每个具体子类的工作方式不同。因为 draw() 是虚函数，move() 方法将始终调用适当版本的 draw()，即使对 draw() 的调用是通过指向抽象类 Shape 的指针进行的。

Box 和 Tent 类是继承层次结构顶端的具体类。它们定义特定的具体图形，并实现成员函数 draw()，该函数使用图形指定的颜色在当前位置绘制图形。Box 类通过指定其左上角的位置以及宽度和高度来定义矩形图形。Tent 类定义一个具有水平底边的三角形，其另外两边长度相等，高度为底边长度的一半。Tent 对象通过给出其底边左端点的位置以及底边长度来指定。例如，底边长度为 5 的帐篷看起来像这样：

```
*
* * *
* * * * *
```

Box 和 Tent 类可以在 ShapeAnimator.h 的第 50–69 行中看到。

ComplexShape 类提供了一种机制，用于将一组简单图形组装成一个可以使用单个命令移动的单个图形。该类维护一个指向 Shape 对象的指针向量，并通过调用其集合中所有 Shape 对象的 move() 方法来实现其 move() 方法。同样，ComplexShape 具有一个 setDirection() 方法，可用于使其所有组成图形向同一方向移动。该类本身位于 ShapeAnimator.h 文件的第 73–80 行，其 move() 方法在 ShapeAnimator.cpp 文件的第 128–132 行中实现。

## ShapeAnimator.h 的内容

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

## ShapeAnimator.cpp 的内容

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

