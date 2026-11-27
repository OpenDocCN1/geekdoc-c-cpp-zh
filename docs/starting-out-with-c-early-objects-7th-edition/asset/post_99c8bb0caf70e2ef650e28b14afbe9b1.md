
position.x = col;
SetConsoleCursorPosition(screen, position);
/*
***************************************************************/
void displayprogram(HANDLE screen)
{
    placeCursor(screen, 3, 25);
    cout << "********** Data Entry Form **********" << endl;
    placeCursor(screen, 5, 25);
    cout << "Name: ";
    placeCursor(screen, 7, 25);
    cout << "Age: ";
    placeCursor(screen, 7, 55);
    cout << "Gender (M/F): " << endl;
}
/*
***************************************************************/
void getUserInput(HANDLE screen, userInfo &input)
{
    placeCursor(screen, 5, 21);
    getline(cin, input.name);
    placeCursor(screen, 7, 29);
    cin >> input.age;
    placeCursor(screen, 7, 55);
    cin >> input.gender;
}
/*
***************************************************************/
void displaydata
/*

void displayGraphics(IMAGE image, int screenWidth)
{
    placeScreen(image, 0, 0);
    cout << "Move to the data you entered:";
    cout << "Name: " << input.name << endl;
    cout << "Age: " << input.age << endl;
    cout << "Gender: " << input.gender << endl;
}

![](img/c9f24889fd2f47832bbfd58a740f2229_774_0.png)

## 7.17 Tying It All Together: Yoyo Animation

With what you have learned in this chapter you can now create simple text-based graphics. To do that, simply arrange characters in different patterns to form images on the screen. Then animate those images, giving the illusion of motion, by erasing them from their old positions and redrawing them in new ones on the screen. To erase a character from the screen simply write a blank “ ” on top of it.

## Program 7-21

```cpp
// This program creates a simple animation using Windows
// functions to animate a yo-yo moving down and up.
#include <iostream>
#include <windows.h> // Needed to set cursor positions
using namespace std;

int main()
{
    HANDLE screen = GetStdHandle(STD_OUTPUT_HANDLE);
    COORD pos = { 40, 3 }; // Start position
    SetConsoleCursorPosition(screen, pos);
    cout << "O";
    for (int count = 0; count < 10; count++)
    {
        Sleep(500);
    }
    // Watch the yo-yo go down & back up 3 times
    for (int times = 1; times <= 3; times++)
    {
        // Yo-yo moves down
        while (pos.Y < 20) // pos.Y is the row
        {
            // Move the yo-yo down 1 position and then pause
            SetConsoleCursorPosition(screen, pos);
            cout << " " << endl;
            pos.Y++;
        }
        // yo-yo winds back up
        while (pos.Y > 0)
        {
            // Erase yo-yo at current position
            SetConsoleCursorPosition(screen, pos);
            cout << " ";
            // Redraw yo-yo one position closer
            SetConsoleCursorPosition(screen, pos);
            cout << "^" << endl;
            pos--;
            Sleep(100);
        }
    }
    return 0;
}
```

You will need to run the program to see the animation as the yo-yo unwinds and then winds back up on its string.

- :
- :
- :
- :
- :
- :
- 0

## Review Questions and Exercises

### Fill-in-the-Blank and Short Answer

- 1. What does ADT stand for?

- 2. Which of the following must a programmer know about an ADT to use it?

- A) What values it can hold

- B) What operations it can perform

- C) How the operations are implemented

- 3. The two common programming methods in practice today are __________ and __________.

- 4. __________ programming is centered around functions, or procedures, whereas __________ programming is centered around objects.

- 5. An object is a software entity that combines both __________ and __________ in a single unit.

- 6. An object is a(n) __________ of a class.

- 7. Creating a class object is often called the __________ of a class.

- 8. Once a class is declared, how many objects can be created from it?
- A) 1
- B) 2
- C) Many

- 9. An object's data items are stored in its __________.

- 10. The procedures, or functions, an object performs are called its __________.

- 11. Bundling together an object's data and procedures is called __________.

- 12. An object's members can be declared public or private.
- A public member can be accessed by __________.
- A private member can be accessed by __________.

- 13. Normally a class's data members are declared to be private and its member functions are declared to be public:

- 14. A class member function that uses, but does not change, the value of a member variable is called a(n) _______.

- 15. A class member function that changes the value of a member variable is called a(n) _______.

- 16. When a member function's body is written inside a class declaration, the function is a(n) _______ function.

- 17. A class constructor is a member function with the same name as the _______.

- 18. A constructor is automatically called when an object is _______.

- 19. Constructors cannot have a(n) _______ type.

- 20. A(n) _______ constructor is one that requires no arguments.

- 21. A destructor is a member function that is automatically called when an object is _______.

- 22. A destructor has the same name as the class, but is preceded by a(n) _______ character.

- 23. A constructor whose parameters all have default values is a(n) _______ constructor.

- 25. A class may only have one default ________ and one ________

- 26. In general it is considered good practice to have member functions avoid doing ________

- 27. When a member function forms part of the interface through which a client program can use the class, the function must be made ________

- 28. When a member function performs a task internal to the class and should not be called by a client program, the function should be made ________

- 29. True or false: A class object can be passed to a function, but cannot be returned by a function.

- 30. True or false: C++ class objects are always passed to functions by reference.

- 31. It is considered good programming practice to store the declaration for a class, its function definitions, and the client program that uses the class in ________ files.

- 32. If you were writing a class declaration for a class named CStudent and wanted to place it in its own file, what should you name the file?

- 33. If you were writing the definitions for the CStudent class member functions and wanted to place these in their own file, what should you name the file?

- 34. A structure is like a class, but normally only contains member variables and no

- 35. By default, are the members of a structure public or private?

- 36. Before a structure variable can be created, the structure must be.

- 37. When a structure variable is created its members can be initialized with either a(n) ______ or a(n) ______.

- 38. The ______ operator is used to access structure members.

- 39. An Inventory structure is declared as follows:

```cpp
struct Inventory
{
    int partNum;
    string description;
    int onHand;
};
```

Write a definition statement that creates an Inventory variable named part1 and initializes it with an initialization list so that its code is 565 and its quantity is 110.

- 40. A Car structure is declared as follows:

```cpp
struct Car
{
    string make;
    int yearModel;
    double cost;
};
Car(string mk, int y, double c)
{
    make = mk; yearModel = y; cost = c;
}
```

Write a definition statement that defines a Car structure variable initialized with the following information:

- 41. Declare a structure named TempScale, with the following members:

```cpp
typedef struct {
    double celsius;
    double fahrenheit;
} TempScale;
```

Next, declare a structure named reading, with the following members:

```cpp
struct reading {
    int id;
    struct TempScale temperature; // a TempScale structure
};
```

Next, define a reading structure variable named today.

Now write statements that will store the following data in the reading variable.

- - Wind speed: 37 mph
- - Humidity: 32%
- - Fahrenheit temperature: 32 degrees
- - Celsius temperature: 0 degrees

- 42. Write a function called showReading. It should have a parameter that accepts a Reading structure variable (see question 41) and should display the values of the structure's member variables on the screen.

- 43. Write a function called inputReading that has a parameter to accept a Reading structure reference variable (see question 41). The function should ask the user to enter values for each member of the structure.

- 44. Write a function called getReading, which returns a Reading structure (see question 41). The function should ask the user to enter
