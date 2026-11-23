
Thus, our program is now

```
Circle littleCircle;
Circle bigCircle;

void setup()
{
  size(200, 200);
  littleCircle = new Circle(30, 50, 20);
  bigCircle = new Circle(100, 150, 60);
}

void draw()
{
  background(200, 200, 200);
  littleCircle.render();
  bigCircle.render();

  if (mousePressed)
  {
    littleCircle.update();
    bigCircle.update();
  }
}
```

```
class Circle
{
  int column;
  int row;
  int diameter;

  Circle(int columnInitial, int rowInitial, int diameterInitial)
  {
    column = columnInitial;
    row = rowInitial;
    diameter = diameterInitial;
  }

  void render()
  {
    ellipse(column, row, diameter, diameter);
  }

  void update()
  {
    int radius = diameter / 2;
    float mouseDistance = dist(mouseX, mouseY, column, row);
    if (mouseDistance < radius)
    {
        column = mouseX;
        row = mouseY;
    }
  }
}
```

When we run our program, two Circle objects are instantiated behind the scenes, which we can now visualize as

![](img/d1536b76dc9068b304a24b0563beff53_558_0.png)

Also, because of the update() method of each object that is called when the mouse is pressed, we are now able to click and drag each of the circles around the canvas:

![](img/d1536b76dc9068b304a24b0563beff53_558_1.png)

Save the ObjectsAndClasses program. We will continue working with it in the next section.

## Arrays of Objects

Return to the ObjectsAndClasses program. In creating our Circle class, we have created a new kind of object. Thus, we can declare any number of objects of type Circle that we wish. We can also have arrays of objects. To illustrate, let's create an array of Circle objects.

Select File > Save As and resave the ObjectsAndClasses program as ObjectArray.

![](img/d1536b76dc9068b304a24b0563beff53_559_0.png)

We can create an array of Circle objects by modifying our main program to the following:

```
int numberOfCircles = 5;
Circle[] circles;

void setup()
{
    size(200, 200);

    int startColumn;
    int startRow;
    int startDiameter;

    circles = new Circle[numberOfCircles];
    for (int count = 0; count < circles.length; count = count + 1)
    {
        startColumn = int(random(width));
        startRow = int(random(height));
        startDiameter = int(random(20, 60));
        circles[count] = new Circle(startColumn, startRow, startDiameter);
    }
}

void draw()
{
    background(200, 200, 200);

    for (int count = 0; count < circles.length; count = count + 1)
    {
        circles[count].render();
    }
}

if (mousePressed)
{
    for (int count = 0; count < circles.length; count = count + 1)
    {
        circles[count].update();
    }
}
```

```
class Circle
{
    int column;
    int row;
    int diameter;

    Circle(int columnInitial, int rowInitial, int diameterInitial)
    {
        column = columnInitial;
        row = rowInitial;
        diameter = diameterInitial;
    }

    void render()
    {
        ellipse(column, row, diameter, diameter);
    }

    void update()
    {
        int radius = diameter / 2;
        float mouseDistance = dist(mouseX, mouseY, column, row);
        if (mouseDistance < radius)
        {
            column = mouseX;
            row = mouseY;
        }
    }
}
```

We do not need to make any changes to our Circle class. We can visualize the behind-the-scenes creation of this array of Circle objects as

![](img/d1536b76dc9068b304a24b0563beff53_560_0.png)

Now, when we run our program, we see five Circle objects that can each be dragged individually around the canvas:

![](img/d1536b76dc9068b304a24b0563beff53_561_0.png)

Save and close the ObjectsAndClasses program.

## Object-Oriented Programming (OOP)

At the outset of this book, we built our programs out of simple statements. This is sometimes called imperative programming. Eventually, we arranged these statements into functions, marking a move into what is known as procedural programming.

Now that we have had an introduction to objects, we have taken steps in the direction of object-oriented programming, also known as OOP. In OOP languages such as Java, the fundamental unit for building programs is an object, and accordingly, every program that is written is comprised of one or more classes. Moving on to OOP is a challenging step that is beyond the scope of this book. However, after having learned what you have through this book, you are now in an excellent position to begin to make this step if you choose to do so. Congratulations!

## Summary

This chapter provided a very brief introduction to creating our own type of objects by creating a new class.

- An object is a special type of structure that contains
  1) Variables that serve as attributes of the object
  2) Functions known as methods, which make use of the attribute variables.
- A class defines a type of object.
- An object is also known as an instance of a particular class.
- A constructor has similarities to a function (method) and is used to create an object in memory and to initialize the attribute variables of an object.
- A constructor is called using the new operator.
- Using a constructor to create a new object is also known as instantiating that object.
- Multiple objects of the same class can be instantiated within a single program.
- Arrays of objects can be created.

## Exercises

1) Type in the following program and run it:

```
void setup()
{
  size(200, 200);

  Square firstSquare = new Square();
  firstSquare.render();

  Square secondSquare = new Square();
  secondSquare.render();
}

class Square
{
  int column;
  int row;
  int side;

  Square()
  {
    side = int( random(50, 100) );
    column = int( random(width - side) );
    row = int( random(height - side) );
  }

  void render()
  {
    rect(column, row, side, side);
  }
}
```

2) Type in the following program and run it:

```
void setup()
{
  size(400, 400);

  Target bigTarget = new Target(80);
  bigTarget.render();

  Target smallTarget = new Target(20);
  smallTarget.render();
}

class Target
{
  int column;
  int row;
  int gold;// diameter of gold circle

  Target(int givenGold)
  {
    column = int( random(width) );
    row = int( random(height) );
    gold = givenGold;
  }

  void render()
  {
    fill(0, 158, 206); // blue
    ellipse(column, row, gold * 3, gold * 3);

    fill(217, 25, 25); // red
    ellipse(column, row, gold * 2, gold * 2);

    fill(251, 212, 0); // gold
    ellipse(column, row, gold, gold);
  }
}
```

![](img/d1536b76dc9068b304a24b0563beff53_564_0.png)

Taylor & Francis

Taylor & Francis Group

http://taylorandfrancis.com

## Index

- A
  - Active mode, 356-358
  - Algorithm, xxiv, 187
  - Analog thermometer, 164-167
  - AND (&&) operator, 220
    - rolling two dice, 220-222
  - Animation, and interactivity, xxx-xxxi
  - arc() function, 26-31, 107-108
  - Argument, 9, 378-379
  - Arithmetic expression, 63
  - Arithmetic operations, 55-63
    - evaluating expressions, 63
    - float, 58-63
    - fractions, 59-60
    - trouble with fractions on computers, 60-63
    - int, 55-58
      - calculating remainder with modulo operator, 57-58
      - integer division, 56-57
    - order of operations, 63-65
    - parentheses, 65
  - Arrays, 453-500
    - accessing element, 458-459
    - calculating average temperature, 472-480
    - choosing loop conditions, 464-465
    - creating, with new operator, 486-488
    - declaring, 455-456
    - definition, 453-455
    - displaying, 458
    - filling, with random numbers, 488-492
    - graphical example, 480-485
    - increment (++) and decrement (--) operators, 493
    - initializing, with specific values, 456-458
    - inputting names, 494-497
    - interactive example, 494-497
    - length property of, 465-472
    - linear search, 497-500
    - loop counter variable names, 492-493
    - printArray() function, 458
    - processing, 460-464
    - searching, 497-500
    - storing value in, 459-460
    - Yahtzee example, 488-492
  - Aspect ratio, 159, 160
  - Assignment statement, 78, 416, 418
    - expressions in, 88-95
    - using variable on right-hand side of, 91-95
  - Attributes, 505
    - setting, 511-512
- B
  - background() function, 37-38
  - balloon() function, 371-374, 375-382
  - Base-2 representation, see Binary representation
  - Base-10 number system, see Decimal number system
  - Binary digit, see Bit
  - Binary number, 63
  - Bit, 61
  - Block of statements, 189
  - Boolean expression, 188
  - boolean variables, 229
    - using, to store condition, 230-235
  - Byte, 62
- C
  - Camel case, 75
  - char() function, 162-163
  - char type, 110-114
  - Circle class, 506, 507, 509
  - Class, 114, 506
  - Color's opacity, see RGBA color model
  - Commenting/uncommenting, 284
  - Compound Boolean expressions, 220, 222
  - Computer programming, xxii, xxiv
  - Computer software, xxiii, xliv
  - Conditional statements, 187
