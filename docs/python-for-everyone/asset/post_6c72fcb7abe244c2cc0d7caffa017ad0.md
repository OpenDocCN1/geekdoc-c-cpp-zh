
## WORKED EXAMPLE 9.2 A Die Class

In Worked Example 5.3, we developed a graphical program that simulated the rolling of five dice. In that program, we used a top-down design and divided each task into separate functions. But one part of the program is a prime candidate for implementation as a class.

**Problem Statement** Define and implement a class to model a six-sided die that can be rolled and drawn on a canvas. This class can then be used in other programs that call for rolling or drawing a die.

![](img/750b92790cdabe8df976962ba8bc905d_514_0.png)

## Class Design

The common die is a six-sided object and each side (or face) contains from one to six dots. The number of dots indicates the face value. When a die is rolled, one of the six faces ends up on top. This is the value of the die after the roll.

We want to design a class that models a six-sided die that, when rolled, can display a graphical representation of the top face on a canvas. To use an instance of a `Die` in this fashion, as was done in the `roll1dice` program developed in Worked Example 5.3, the class must define the following operations:

- Create a die whose position and size is provided by the user.
- Access the position and size of the die.
- Roll the die.
- Access the value of the face shown on top of the die.
- Set the color used to draw the die.
- Draw the die on a canvas.

After specifying the operations, we need to determine what data must be stored in a `Die` object. To draw the die on a canvas requires the x- and y-coordinates of the upper-left corner of the die and the size of the die. In the earlier program, there were three colors needed to draw the die: the fill and outline colors of the face and the color of the dots. When a die is rolled, the top face will have one of the six values. This value must be stored as an instance variable. In total, we will need seven instance variables: `_x`, `_y`, `_size`, `_fillColor`, `_outlineColor`, `_dotColor`, `_topValue`.

![](img/750b92790cdabe8df976962ba8bc905d_514_1.png)

## Class Implementation

To begin the implementation of the `Die` class, we start with the constructor. To make it as portable as possible, we allow the user to specify the size of the die and the coordinates where the upper-left corner of the die will be drawn. We specify a default size of 60 pixels to match what was used in the earlier program. By default, the die will be drawn with a white face, black frame, and black dots.

```
## A simulated 6-sided die that can be rolled and drawn on a canvas.
#
class Die :
    # Constructs the die.
    # @param x the upper-left x-coordinate of the die
    # @param y the upper-left y-coordinate of the die
    # @param size the size of the die
    #
    def __init__(self, x, y, size = 60) :
        self._x = x
        self._y = y
        self._size = size
        self._value = 1
        self._fillColor = "white"
        self._outlineColor = "black"
        self._dotColor = "black"
```

Several basic operations specified for the Die class will be accessor methods. These simply return the values of the instance variables:

```
## Get the face value of the die.
# @return the face value
def getValue(self) :
    return self._value

## Get the upper-left x-coordinate of the die.
# @return the x-coordinate
def getX(self) :
    return self._x

## Get the upper-left y-coordinate of the die.
# @return the y-coordinate
def getY(self) :
    return self._y

## Get the size of the die.
# @return the die size
def getSize(self) :
    return self._size
```

When a Die object is created, its default colors are set by the constructor. But we want the user to be able to change the colors used to draw the die, so we create two mutator methods:

```
## Set the fill and outline colors of the die face.
# @param fill the fill color
# @param outline the outline color
def setFaceColor(self, fill, outline) :
    self._fillColor = fill
    self._outlineColor = outline

## Set the color used to draw the dots on the die face.
# @param color the dot color
#
def setDotColor(self, color) :
    self._dotColor = color
```

To simulate the rolling of a die, we again use the random number generator to produce a number between 1 and 6, which is assigned to the `_value` instance variable:

```
# Simulates the rolling of the die using the random number generator.
def roll(self) :
    self._value = randint(1, 6)
```

Finally, drawing the face of the die on a canvas is identical to the approach used in Worked Example 5.3. The only difference is that the parameters used to specify the position, size, and color can be extracted from the instance variables:

![](img/750b92790cdabe8df976962ba8bc905d_516_0.png)

```
# Draws the die on the canvas.
# @param canvas the graphical canvas on which to draw the die
def draw(self, canvas) :
    # The size of the dot and positioning will be based on the size of the die.
    dotSize = self._size // 5
    offset1 = dotSize // 2
    offset2 = dotSize // 2 * 4
    offset3 = dotSize // 2 * 7

    # Draw the rectangle for the die.
    canvas.setFill(self._fillColor)
    canvas.setOutline(self._outlineColor)
    canvas.setLineWidth(2)
    canvas.drawRect(self._x, self._y, self._size, self._size)

    # Set the color used for the dots.
    canvas.setColor(self._dotColor)
    canvas.setLineWidth(1)

    # Draw the center dot or middle row of dots, if needed.
    if self._value == 1 or self._value == 3 or self._value == 5 :
        canvas.drawOval(self._x + offset2, self._y + offset2, dotSize, dotSize)
    elif self._value == 6 :
        canvas.drawOval(self._x + offset1, self._y + offset2, dotSize, dotSize)
        canvas.drawOval(self._x + offset3, self._y + offset2, dotSize, dotSize)

    # Draw the upper-left and lower-right dots, if needed.
    if self._value > 2 :
        canvas.drawOval(self._x + offset1, self._y + offset1, dotSize, dotSize)
        canvas.drawOval(self._x + offset3, self._y + offset3, dotSize, dotSize)

    # Draw the lower-left and upper-right dots, if needed.
    if self._value > 4 :
        canvas.drawOval(self._x + offset1, self._y + offset3, dotSize, dotSize)
        canvas.drawOval(self._x + offset3, self._y + offset1, dotSize, dotSize)
```

See the ch09/die.py module in the companion code for the complete implementation of the Die class and the ch09/roll1die.py program that uses the class to simulate the rolling of five dice.

## Computing & Society 9.2 Open Source and Free Software

![](img/750b92790cdabe8df976962ba8bc905d_517_0.png)

Most companies that produce software regard source code as a trade secret. After all, if customers or competitors had access to the source code, they could study it and create similar programs without paying the original vendor. For the same reason, software vendors disallow secret source code. If a company goes out of business or decides to discontinue support for a computer program, its users are left stranded. They are unable to fix bugs or adapt the program to a new operating system. Nowadays, some software packages are distributed as “open source” or “free software,” meaning that the term “free” doesn’t refer to price, but to the freedom to inspect and modify the source code. Richard Stallman, a famous computer scientist and winner of a MacArthur “genius” grant, pioneered the concept of free software. He is the inventor of the Emacs text editor and the original author of the GNU project, an effort to create a completely free version of a UNIX compatible operating system. All programs of the GNU project are licensed under the General Public License or GPL. The GPL allows you to make as many copies as you wish, make any modifications to the source, and redistribute the original and modified programs, charging nothing at all or however much you wish. In return, you must agree that your modifications also fall under the GPL. You must give out the source code to any changes that you distribute, and anyone else can distribute them under the same conditions. The GPL and similar open source licenses, for example, the GNU Lesser License, encourage users to enjoy the freedom to use and modify the software, and in return they are obliged to share any improvements as they make. Many programs, such as the Linux operating system and the GNU C++ compiler, are distributed under the GPL.

Some commercial software vendors have attacked the GPL as “viral” and have threatened the commercial software sector. Other companies have a more nuanced strategy, producing proprietary open source software while also contributing to open source projects.

Frankly, open source is not a panacea and there is plenty of room for the commercial software sector. Open source software often lacks the polish of commercial software because many of the programmers are volunteers who are interested in solving their own problems, not in making a product that is easy to use by others. Some product categories are not available at all as open source software because the development work is unattractive when there is little promise of commercial gain. Open source software has been most successful in areas that are of interest to programmers, such as the Linux operating system, Web servers, and programming tools.

On the positive side, the open software community can be very competitive and creative. It is common to see several competing projects that take ideas from each other, all rapidly becoming more capable. Having many programmers involved, all reading the source code, often means that bugs tend to get squashed quickly. Eric Raymond describes open source development in his famous article “The Cathedral and the Bazaar” (http://catb.org/~esr/writings/cathedral-bazaar/). Eric Raymond is a free software hero. He writes “Given enough eyeballs, all bugs are shallow”.

![](img/750b92790cdabe8df976962ba8bc905d_517_1.png)

Richard Stallman, a pioneer of the free source movement.

## CHAPTER SUMMARY

### Understand the concepts of classes, objects, and encapsulation.

![](img/750b92790cdabe8df976962ba8bc905d_517_2.png)

- A class describes a set of objects with the same behavior.
- Every class has a public interface: a collection of methods through which the objects of a class can be manipulated.
- Encapsulation is the act of providing a public interface and hiding the implementation details.
- Encapsulation enables changes in the implementation without affecting users of a class.

![](img/750b92790cdabe8df976962ba8bc905d_517_3.png)
