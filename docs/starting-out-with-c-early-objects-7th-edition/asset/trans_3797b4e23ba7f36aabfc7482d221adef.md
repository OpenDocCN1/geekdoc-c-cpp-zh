

使其所有组成形状朝同一方向移动。该类本身位于 Shapekinemator.h 文件的第 70-78 行，其 move() 方法在 Shapekinemator.cpp 文件的第 126-129 行实现。

## Shapekinemator.h 的内容

```cpp
#include "cocos2d.h"
#include "cocos-ext.h"
#include "reactor.h"
#include <vector>

using namespace cocos2d;

class Shapekinemator : public CCNode {
    // A global constant can be included in more than one cpp file,
    // but only in the header to the output console
    static const float kDefaultSpeed = kDefaultSpeed_MAX;

    // A shape's direction and speed are set up to move in that direction,
    // The new speed is a virtual member function,
    class shape {
    public:
        virtual void setAcceleration(float dx, int dy)
        { dx = dx; dy = dy; }
        void setAcceleration(float dx, int dy)
        { dx = dx; dy = dy; }
        virtual void move() = 0;
    protected:
        float dx, dy; // Direction of motion
    };

    // A singleShape is drawn at a given position in a specified color,
    // and the singleShape is public shape
    class SimpleShape : public shape {
    public:
        virtual void draw() = 0;
        void getPosition(int x, int y)
        {
            row = x; col = y;
            setAcceleration(row, col);
        }
        void setColor(float r, float g, float b)
        {
        }
        int getColor() { return color; }
        virtual void move() {}
    private:
        int color;
        Point center; Point position;
    };

    // A box is a particular type of shape.
    class Box : public SimpleShape
    {
    public:
        virtual void draw();
    };

    // A Triangle is an isosceles triangle whose horizontal base has a
    // given length and whose height is half the length of the base.
    // The position of the triangle is the left end point of the base.
    class Triangle : public SimpleShape
    {
    public:
        virtual void draw();
    };

    // A CompositeShape is made up of simpler shapes. It is represented
    // as a vector of pointers to the simpler shapes that make it up.
    class CompositeShape : public Shape
    {
    public:
        CompositeShape(vector<Shape*>, int shapeCount);
        virtual void move();
        virtual void transform(int dx, int dy);
    private:
        vector<Shape *> shapes;
    };
}
```

## Shapemover.cpp 的内容

```cpp
#include "Shapemover.h"

// Move a single shape one step by erasing the shape
// at its old position, changing its position, and then
// redrawing the shape at its new position.
//********************************************************************
void SimpleShape::move()
{
  int dx, dy; // Direction of motion
  int saveColor = color;
  draw(); // Drawing in color 0 erases the shape
  color = 0;
  // Compute the new position of the shape by adding a step in
  // x-direction (dx) and y-direction (dy) to the current position
  position.x += dx;
  position.y += dy;
  color = saveColor;
  // Draw the shape at its new position in its specified color
  draw();
}
//********************************************************************
// Draw a text at its position ....
//********************************************************************
void Text::draw()
{
  setcolor(color);
  settextstyle(DEFAULT_FONT, HORIZ_DIR, 1);
  // Set the text attributes
  settextjustify(CENTER_TEXT, CENTER_TEXT);
  outtextxy(position.x, position.y, textString());
  gettextsettings(&textinfo);
  pos.x = textinfo.textx + textinfo.textwidth / 2;
  pos.y = textinfo.texty + textinfo.textheight / 2;
}

// Draw the lines that form the text beginning with
for (int i = 0; i < (baseLength + 1) / 2; ++i)
{
}

// SetConsoleCursorPosition(outHandle, pos);
// draw a horizontal line of a given length
for (int k = 0; k <= currentlength; k++)
{
    cout << "*";
}
}

void clrscr()
{
    COORD coord;
    DWORD written;
    FillConsoleOutputCharacter(outHandle, ' ',
    getConsoleWindowInfo(outHandle), coord,
    &written);
    FillConsoleOutputAttribute(outHandle,
    getConsoleWindowInfo(outHandle), coord,
    &written);
    SetConsoleCursorPosition(outHandle, coord);
}

// set the color attribute for the box
void textbackground(int color)
{
    // make the lines that make up the box
    for (int x = 0; x <= height; x++)
    {
        SetConsoleCursorPosition(outHandle, pos);
        for (int y = 0; y <= width; y++)
        {
            cout << "*";
        }
        cout << endl;
    }
    // set normal text attribute
    SetConsoleTextAttribute(outHandle, 7);
}
```

// Constructor sets the color, position, and *
// draws the box at its initial position *
// *
// ---------------------------------------------------------- *
// *
TextView::TextView(int xpos, int ypos, int width, int height)
{
    setColor(color);
    setPosition(xpos, ypos);
    this->width = width;
    this->height = height;
    draw();
}

// Constructor sets the color for a Text shape, *
// length of its base and draws it at its *
// initial position *
// *
TextView::TextView(int baseHeight, int baseColor, int baseLength)
{
    setColor(baseColor);
    width = baseLength;
    height = baseHeight;
    draw();
}

// Constructor builds a complex shape by assembling a vector of *
// constituent shapes *
// ---------------------------------------------------------- *

```cpp
ComplexShape::ComplexShape(int shapeCount)
{
    shapes = new Shape * [shapeCount];
    for (int k = 0; k < shapeCount; k++)
        shapes[k] = NULL;
    numShapes = shapeCount;
    nextShape = 0;
}

// Moves a complex shape by moving the
// component shapes.
void ComplexShape::move(int dx, int dy)
{
    for (int k = 0; k < numShapes; k++)
        shapes[k]->move(dx, dy);
}

// Sets the direction of a complex shape by setting the
// direction of each component shape.
void ComplexShape::setDirection(int dx, int dy)
{
    // Set the direction for the ComplexShape object so
    // its draw member function will know which
    // direction to draw.
    this->dx = dx;
    this->dy = dy;
    // Set the directions for the component shapes as
    // well; move() will work correctly
    // because each shape's direction will be
    // shapes[k]->setDirection(dx, dy);
}
```

接下来的程序 15-7 说明了这些类的用法。程序首先在第 7-8 行创建两个简单形状：一个文本和一个盒子。文本在原点处创建，盒子在 (10, 10) 处创建。程序将文本向右移动。在第 14-26 行，程序在将文本向右移动的同时将盒子向下移动。当两个形状彼此相距几个坐标时，程序停止运动。第 27-31 行将文本向下移动并将盒子向右移动，直到简单形状，然后将复杂形状沿对角线向下并向右移动。最后，在第 40-46 行，程序将盒子水平向右移动。

```cpp
// This program illustrates the use of the various Shape
// classes and subclasses to do graphic animation.
#include "SimpleWindow.h"
int main()
{
    // create a text and a box
    Text text(Point(100, 50), "Hello, World!");
    Box box(45, 45, 75);

    // Draw the text and the box
    text.draw();
    box.draw();

    // Get initial direction of motion for the two shapes
    int xdir = randInt(-2, 2); // Text moves horizontally
    int ydir = randInt(-2, 2); // Box moves horizontally to the left

    // Simultaneously move the text and the box, this makes them
    // move toward each other
    for (int k = 0; k <= 200; k++)
    {
        sleep(750);
        text.move(xdir, 0);
        box.move(0, ydir);
    }

    // Create a complex shape composed of the text and the box
    ComplexShape shapegroup;
    // Move the complex shape (both parts)
    shapegroup.move(10, 2);

    // Get direction for the complex shape and move the
    // complex shape; this moves both the text and the box
    // diagonally to the right
    xdir = randInt(-2, 2);
    ydir = randInt(-2, 2);
    for (int k = 0; k <= 100; k++)
    {
        sleep(750);
        shapegroup.move(xdir, ydir);
    }

    // Move the box by itself horizontally to the right.
    box.setDirection(1, 0);
    for (int k = 0; k <= 100; k++)
    {
        sleep(750);
        box.move(1, 0);
    }

    return 0;
}
```

