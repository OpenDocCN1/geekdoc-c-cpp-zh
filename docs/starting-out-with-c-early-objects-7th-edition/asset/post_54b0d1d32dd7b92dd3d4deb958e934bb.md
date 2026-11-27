
```cpp
cout << "False";
if (answer == answer[0])
    and == "True"
else
    cout << "False";
```

### 10.10 Give an example of the proper way to call the following function in order to negate the variable int num = 7;

```cpp
void negation(int &val)
{
    if (val > 0)
        val = -val;
}
```

### 10.11 Complete the following program skeleton. When finished, the program should ask the user for a length (in inches), convert that value to centimeters, and display the result. You are to write the function convert. (Note: 1 inch = 2.54 cm. Do not modify function main.)

```cpp
#include <iostream>
using namespace std;
// Write your function prototype here.
int main()
{
    double measurement;
    cout << "Enter a length in inches, and it will" << endl
         << "be converted to centimeters: ";
    cin >> measurement;
    convert(measurement);
    cout << fixed << showpoint;
    cout << setprecision(2);
    cout << "That value in centimeters: " << measurement << endl;
    return 0;
}
// Write the function convert here//
```

### 10.12 Look at the following array definition:

```cpp
const int numbers[SIZE] = { 18, 17, 12, 14
};
```

Suppose we want to pass the array to the function processArray in the following manner:

```
processArray(numbers, SIZE);
```

Which of the following function headers is the correct one for the processArray function?

- A) void processArray(const int *array, int size)
- B) void processArray(int * const array, int size)

### 10.13 Assume ip is a pointer to an int. Write a statement that will dynamically allocate an integer variable and store its address in ip, then write a statement that will free the memory allocated in the statement you just wrote.

### 10.14 Assume ip is a pointer to an int. Write a statement that will dynamically allocate an array of 500 integers and store its address in ip, then write a statement that will free the memory allocated in the statement you just wrote.

### 10.15 What is a null pointer?

### 10.16 Give an example of a function that correctly returns a pointer.

### 10.17 Give an example of a function that incorrectly returns a pointer.

## 10.11 Pointers to Class Objects and Structures

CONCEPT: Pointers and dynamic memory allocation can be used with class objects and structures.

Declaring a pointer to a class is the same as declaring any other pointer type. For example, if Rectangle is defined as:

```cpp
class Rectangle {
    int width, height;
};
```

you can declare a pointer to Rectangle and create a Rectangle object by writing

```cpp
Rectangle *prect; // Pointer to Rectangle
Rectangle rect;   // Rectangle object
```

and you can assign the address of rect to prect as follows:

```cpp
prect = &rect;
```

Now suppose that you want to access the members of the rectangle object through the pointer prect. Because *prect is just another way of accessing rect, you might think that the expression

```cpp
*prect.width;
```

will access rect.width, but this is not so. The reason is that the dot selector has higher priority than the * operator, so *prect.width is equivalent to *(prect.width). This last expression is a type error. To get it right, you must use parentheses to force the indirection operator -> to be applied first, as shown here:

```cpp
(*prect).width
```

The following statements will correctly set the dimensions of the rectangle to 10 and 20.

```cpp
(*prect).width = 10;
(*prect).height = 20;
```

The combined use of parentheses, the indirection operator, and the dot selector to access members of class objects via pointers can result in expressions that are hard to read. To solve this problem, C++ provides the structure pointer operator -> to use when you want to access a member of a class object through a pointer. It consists of a hyphen and a greater-than symbol -> written next to each other to look like an arrow. Using the arrow operator, you can set the dimensions of the rectangle with these statements:

```cpp
Rectangle *pRect;
pRect->width = 10;
pRect->height = 20;
```

Member functions of class objects can be called through a pointer. In particular, if pRect is a pointer to an object that has a member function Draw(), then the function can be called with either one of these two (equivalent) expressions:

```cpp
(*pRect).Draw();
pRect->Draw();
```

## Dynamic Allocation of Class Objects

Dynamically allocated class objects are used in programs that build and manage advanced data structures such as lists (studied in Chapter 12) and binary trees (studied in Chapter 18). The new operator allocates memory for objects of the same way that it is used to allocate variables of other types. For example, the following statements allocate a single Rectangle object and set its dimensions:

```cpp
Rectangle * pRect;
pRect = new Rectangle;
```

If Rectangle has a constructor that takes two integer parameters, then you can simultaneously allocate the object and invoke the constructor like this:

```cpp
pRect = new Rectangle(10, 20);
```

Program 10-16 Illustrates these concepts.

### Program 10-16

```cpp
// This program uses name pointers to dynamically allocate
// structures and class objects.
// Gaddis - Starting Out with C++
// Include iostream
// using namespace std;

// Person class
class Person
{
private:
    string name;
    int age;
public:
    Person(string name, int age)
    {
        name = name;
        age = age;
    }
    string getName() { return name; }
    string getAge() { return age; }
};

// Rectangle structure
struct Rectangle
{
    int width, height;
};

int main()
{
    return 0;
}
```

```cpp
// Rectangle *getRect(); // Pointer to Rectangle
// Person *getPerson(); // Pointer to Person

int main()
{
    // Create a rectangle object and access it through a pointer
    Rectangle rect;

    // Set the dimensions of the rectangle
    rect.setWidth(15);
    rect.setHeight(12);

    cout << "Area of the first rectangle is "
         << rect.getWidth() * rect.getHeight()
         << " square units" << endl;

    // Allocate a Rectangle object and access it through a pointer
    rectPtr = new Rectangle;
    rectPtr->setWidth = 7;
    rectPtr->setHeight = 4;

    cout << "Area of the second rectangle is "
         << rectPtr->getWidth() * rectPtr->getHeight()
         << " square units" << endl;
    delete rectPtr;

    // Allocate a Person object and call its members through a pointer
    personPtr = new Person;
    personPtr->setName("Miguel R. Gonzalez");
    cout << "The person's name is " << personPtr->getName() << endl;
    cout << "The person's age is " << personPtr->getAge() << endl;
    delete personPtr;

    return 0;
}
```

> **Program Output**
> Area of the first rectangle is 270
> Area of the second rectangle is 30
> The person's name is Miguel R. Gonzalez
> The person's age is 23

## Pointers to Class Objects as Function Parameters

Pointers to structures and class variables can be passed to functions as parameters. The function receiving the pointer can then use it to access or modify members of the structure. This is shown in Program 10-17.

### Program 10-17

```cpp
// This program illustrates pointers to class objects
// and structures as parameters of functions.
#include <iostream>
#include <string>
using namespace std;

// Person class
class Person
{
private:
    string name;
    int age;
public:
    Person(string name, int age)
    {
        name = name;
        age = age;
    }
    int getAge() { return age; }
    string getName() { return name; }
};

// Rectangle structure
struct Rectangle
{
    int width, height;
};

// Prototypes
void magnify(Rectangle *rect, int factor);
void output(Rectangle *rect);

int main()
{
}
```

```cpp
// Create, then magnify a Rectangle by a factor of 3
Rectangle rect;
rect.width = 4;
rect.height = 2;
cout << "Initial size of rectangle is ";
// output the size of the rectangle
outputRectangle(&rect);
// magnify the rectangle
magnifyRectangle(&rect, 3);
// output the size of the rectangle again
cout << "Size of Rectangle after magnification is ";
outputRectangle(&rect);
// Create a Person and fill its fields of the person's name
// and the length of the name (See Ex. #2, #3)
Person person;
cout << "The name is ";
cin >> person.name;
cout << "The name has length " << lengthOfName(person) << endl;
return 0;
}
///////////////////////////////////////////////////////////
// Output the dimensions of a rectangle
void outputRectangle(const Rectangle *rect)
{
    cout << "width: " << rect->width << " height: "
         << rect->height << endl;
}
///////////////////////////////////////////////////////////
// Returns the number of characters in a person's name
int lengthOfName(const Person *p)
{
    string name = p->name;
    return name.length();
}
```

```cpp
// Stretch the width and height of a rectangle by
// a specified factor
void magnifyRectangle(Rectangle *rect, int factor)
{
    rect->width = rect->width * factor;
    rect->height = rect->height * factor;
}
```

**Program Output**
Initial size of rectangle is width: 4 height: 2
Size of Rectangle after magnification is width: 12 height: 6
The name Jones has length 5
