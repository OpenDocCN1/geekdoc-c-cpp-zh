
## Summary

With the completion of this hour, you should now be comfortable with how pointers and references are created in C++ and understand their strengths and weaknesses.

A pointer is a variable that holds a memory address, whereas a reference is an alias.
Both provide forms of indirection that enable functions to be more, well, functional.
In many cases, however, you'll find that references are the better choice.

## Q&A

Q. Why have pointers if references are easier?
A. References cannot be NULL, and they cannot be reassigned. Pointers offer greater flexibility, but are slightly more difficult to use.

Q. Why would you ever return by value from a function?
A. If the object being returned is local, you must return by value or you will be returning a reference to a nonexistent object.

Q. Given the danger in returning by reference, why not always return by value?
A. There is much greater efficiency in returning by reference. Memory is saved, and the program runs faster.

Q. Where can I go to college to become a clown?
A. One place to go is the Ohio College of Clowning Arts, an institution of higher learning “dedicated to teaching students the ancient and honorable art of the clown.” The school, located in Louisville, Ohio, offers 30 weeks of instruction. Courses include Clown Characterization, Physical Clowning, and Balloons and Magic for the Clown.
The college costs from $1,295 to $1,495. Visit www.ohiocollegeclowningarts.com for more information.

## Workshop

Now that you've had the chance to learn about advanced pointer and reference topics, you can answer a few questions and complete a couple of exercises to firm up your knowledge.

### Quiz

- 1. When dealing with large amounts of data, which approach is better?
  - A. Pass by reference
  - B. Pass by value
  - C. Both approaches are equally valid

- 2. What keyword prevents a called function from changing the value of a pointer?
  - A. static
  - B. enum
  - C. const

- 3. Can you create a reference to a pointer variable?
  - A. Yes
  - B. No
  - C. None of your business

## Answers

- 1. A. Pass by reference, because pass by value causes a copy to be made of the variables being passed. For a large object, this could take considerable time and memory.

- 2. C. Using the const keyword tells the compiler to prevent the called function from changing the value of the pointer. You get the protection of pass by value without paying the cost of making copies.

- 3. A. Yes, but you might want to be careful in doing so though because it can get to be confusing—especially considering that pointers are confusing to begin with.

## Activities

- 1. Modify the Leak program to use pointers in the call to TheFunction() and use the proper deletion method to prevent memory leaks.

- 2. Modify the ObjectRef and RefPasser programs to display the addresses of the variables before the function calls and afterward. This will give insight into the mechanism involved.

To see solutions to these activities, visit this book's website at http://cplusplus.cadenhead.org.

This page intentionally left blank

## HOUR 14

## Calling Advanced Functions

### What You'll Learn in This Hour:

- How to overload member functions
- How to support classes with dynamically allocated variables
- How to initialize objects
- How to create copy constructors

### Overloaded Member Functions

In Hour 5, “Calling Functions,” you learned how to implement function overloading by writing multiple functions with the same name but different parameters. Member functions also can be overloaded.

This is demonstrated by the Rectangle program in Listing 14.1, which implements a Rectangle class that has two drawShape( ) functions. One takes no parameters and draws the Rectangle based on the object’s current values. The other takes two values, width and length, and draws a rectangle using those values, ignoring the current values.

### LISTING 14.1 The Full Text of Rectangle.cpp

```cpp
#include <iostream>

class Rectangle
{
public:
    Rectangle(int width, int height);
    ~Rectangle(){}

    void drawShape() const;
    void drawShape(int width, int height) const;

private:
    int width;
    int height;
};

Rectangle::Rectangle(int newWidth, int newHeight)
{
    width = newWidth;
    height = newHeight;
}

void Rectangle::drawShape() const
{
    drawShape(width, height);
}

void Rectangle::drawShape(int width, int height) const
{
    for (int i = 0; i < height; i++)
    {
        for (int j = 0; j < width; j++)
        {
            std::cout << "*";
        }
        std::cout << "\n";
    }
}

int main()
{
    Rectangle box(30, 5);
    std::cout << "drawShape() \n";
    box.drawShape();
    std::cout << "\ndrawShape(40, 2): \n";
    box.drawShape(40, 2);
    return 0;
}
```

The Rectangle program displays two rectangles consisting of asterisks:

```
drawShape():
********************************
********************************
********************************
********************************
********************************
drawShape(40, 2):
****************************************
****************************************
```

On lines 9–10, the drawShape() function is overloaded. The implementation for these overloaded class functions is on lines 23–38.

The version of drawShape() that takes no parameters works by calling the version that takes two parameters, passing in the current member variables. This avoids duplicating similar code in two overloaded functions. When code is duplicated to perform the same task, a change you make later to one function could be overlooked in the other, introducing errors to your program.

The main function on lines 40–48 creates a Rectangle object and calls drawShape() twice, first with no parameters and then with two integers.

The compiler decides which function to call based on the number and type of parameters entered. A potential third overloaded function named drawShape() could take one dimension and use it for both width and height.

### Using Default Values

Just as ordinary functions can have one or more default values, so can each function of a class. The same rules apply for declaring the default values, as illustrated by the Rectangle2 program in Listing 14.2.

### LISTING 14.2 The Full Text of Rectangle2.cpp

```cpp
#include <iostream>

class Rectangle
{
public:
    Rectangle(int width, int height);
    ~Rectangle(){}
    void drawShape(int aWidth, int aHeight,
        bool useCurrentValue = false) const;
private:
    int width;
    int height;
};

Rectangle::Rectangle(int aWidth, int aHeight)
{
    width = aWidth;
    height = aHeight;
}
void Rectangle::drawShape(
    int aWidth,
    int aHeight,
    bool useCurrentValue
) const
{
    int printWidth;
    int printHeight;
    if (useCurrentValue == true)
    {
        printWidth = width;
        printHeight = height;
    }
    else
    {
        printWidth = aWidth;
        printHeight = aHeight;
    }

    for (int i = 0; i < printHeight; i++)
    {
        for (int j = 0; j < printWidth; j++)
        {
            std::cout << "*";
        }
        std::cout << "\n";
    }
}

int main()
{
    Rectangle box(20, 5);
    std::cout << "drawShape(0, 0, true)...\n";
    box.drawShape(0, 0, true);
    std::cout << "\n\ndrawShape(25, 4)...\n";
    box.drawShape(25, 4);
    return 0;
}
```

This program produces the following output:

```
drawShape(0, 0, true)...
************************
************************
************************
************************
drawShape(25, 4)...
************************
************************
************************
************************
************************
```

Listing 14.2 replaces the overloaded drawShape() function with a single function that has default parameters. The function is declared on lines 8–9 to take three parameters. The first two, aWidth and aHeight, are integers. The third, useCurrentValue, is a bool (true or false) that defaults to false.

The implementation for this function begins on line 20. The third parameter, useCurrentValue, is evaluated. If it is true, the member variables width and height are used to set the local variables printWidth and printHeight.

If useCurrentValue is false, either because it defaulted to false or was set by the user to that value, the first two parameters are used to set printWidth and printHeight.
