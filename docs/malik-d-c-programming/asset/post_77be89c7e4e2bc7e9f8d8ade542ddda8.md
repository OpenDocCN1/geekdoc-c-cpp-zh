
Suppose that the command cc invokes the C++ compiler or linker, or both, on the computer's system command line. The command:

```
cc -c clockTypeImp.cpp
```

creates the object file clockTypeImp.obj.

- 2. To create the executable code for the source code file testClockClass.cpp, we compile the source code file testClockClass.cpp, create the object code file testClockClass.obj, and then link the files testClockClass.obj and clockTypeImp.obj to create the executable file testClockClass.exe. The following command on the system command line creates the executable file testClockClass.exe:

```
cc testClockClass.cpp clockTypeImp.obj
```

- 1. To create the object code file for any source code file, we use the command line option -c on the system command line. For example, to create the object code file for the source code file, called exercise.cpp, we use the following command on the system command line:
- cc -c exercise.cpp

- 2. To link more than one object code file with a source code file, we list all of the object code files on the system command line. For example, to link A.obj and B.obj with the source code file test.cpp, we use the command:
- cc test.cpp A.obj B.obj

- 3. If a source code file is modified, it must be recompiled.

- 4. If modifications in one source file affect other files, the other files must be recompiled and relinked.

- 5. The user must have access to the header file and the object code file. Access to the header file is needed to see what the objects do and how to use them. Access to the object code file is needed so that the user can link the program with the object code to produce an executable code. The user does not need access to the source code file containing the implementation details.

As stated in Chapter 1, IDEs Visual C++ 2012 Express, Visual Studio 2012, and C++ Builder put the editor, compiler, and linker all into one package. With one command, the program is compiled and linked with the other necessary files. These systems also manage multiple-file programs in the form of a project. Thus, a project consists of several files, called the project files. These systems usually have a command, called build, rebuild, or make. (Check your system's documentation.) When the build, rebuild, or make command is applied to a project, the system automatically compiles and links all of the files required to create the executable code. When one or more files in the project change, you can use these commands to recompile and relink the files.

## More Examples of Classes

In this section, we give various examples of classes and how to use them in a program.

### EXAMPLE 10-8

The following statements define the class circleType to implement the basic properties of a circle:

```
class circleType
{
public:
    void setRadius(double r);
    //Function to set the radius.
    //Postcondition: if (r >= 0) radius = r;
    //               otherwise radius = 0;
    //

    double getRadius();
    //Function to return the radius.
    //Postcondition: The value of radius is returned.

    double area();
    //Function to return the area of a circle.
    //Postcondition: Area is calculated and returned.

    double circumference();
    //Function to return the circumference of a circle.
    //Postcondition: Circumference is calculated and returned.

    circleType(double r = 0);
    //Constructor with a default parameter.
    //Radius is set according to the parameter.
    //The default value of the radius is 0.0;
    //Postcondition: radius = r;

private:
    double radius;
};
```

The definitions of the member functions are as follows:

```
void circleType::setRadius(double r)
{
    if (r >= 0)
        radius = r;
    else
        radius = 0;
}
```

```
double circleType::getRadius()
{
    return radius;
}

double circleType::area()
{
    return 3.1416 * radius * radius;
}

double circleType::circumference()
{
    return 2 * 3.1416 * radius;
}

circleType::circleType(double r)
{
    setRadius(r);
}
```

The following illustrates how to use the class circleType in a program:

```
//The user program that uses the class circleType
#include <iostream>
#include <iomanip>
#include "circleType.h"

using namespace std;

int main()
{
    circleType circle1(8);
    circleType circle2;

    double radius;

    cout << fixed << showpoint << setprecision(2);

    cout << "Line 7: circle1 - "
         << "radius: " << circle1.getRadius()
         << ", area: " << circle1.area()
         << ", circumference: " << circle1.circumference()
         << endl;

    cout << "Line 8: circle2 - "
         << "radius: " << circle2.getRadius()
         << ", area: " << circle2.area()
         << ", circumference: " << circle2.circumference()
         << endl << endl;

    cout << "Line 9: Enter the radius of a circle: ";
    cin >> radius;
    cout << endl;
```

```
circle2.setRadius(radius);                    //Line 12
cout << "Line 13: After setting the radius." << endl; //Line 13
cout << "Line 14: circle2 - "
     << "radius: " << circle2.getRadius()
     << ", area: " << circle2.area()
     << ", circumference: " << circle2.circumference()
     << endl;                                //Line 14
return 0;                                     //Line 15
} //end main                                  //Line 16
```

**Sample Run:** In this sample run, the user input is shaded.

```
Line 7: circle1 - radius: 8.00, area: 201.06, circumference: 50.27
Line 8: circle2 - radius: 0.00, area: 0.00, circumference: 0.00
Line 9: Enter the radius of a circle: 5.5
Line 13: After setting the radius.
Line 14: circle2 - radius: 5.50, area: 95.03, circumference: 34.56
```

The preceding program works as follows. The statements in Lines 3 and 4 create the objects circle1 and circle2. The radius of circle1 is set to 8; and the radius of circle2 is set to 0 by using the default value by the constructor. The statements in Lines 7 and 8 output the data of circle1 and circle2. The statements in Lines 9 and 10 prompt the user to enter the radius of a circle and store the radius in the variable radius. The statement in Line 12 uses the member function setRadius and the value of radius to set the radius of circle2. The statement in Line 14 outputs the (new) data of circle2.

### EXAMPLE 10-9

In Example 6-4, in Chapter 6, the function rollDice rolls a pair of dice until the sum of the numbers rolled is a given number and returns the number of times the dice are rolled to get the desired sum. In fact, we can design a class that implements the basic properties of a die. Consider the definition of the following class die.

```
class die
{
public:
   die();
   //Default constructor
   //Sets the default number rolled by a die to 1

   void roll();
   //Function to roll a die.
   //This function uses a random number generator to randomly
   //generate a number between 1 and 6, and stores the number
   //in the instance variable num.

   int getNum() const;
   //Function to return the number on the top face of the die.
   //Returns the value of the instance variable num.

private:
    int num;
};
```

The definitions of the member functions are given next.

```
die::die()
{
    num = 1;
    srand(time(0));
}
```

```
void die::roll()
{
    num = rand() % 6 + 1;
}
```

```
int die::getNum() const
{
    return num;
}
```

The following program shows how to use the class die in a program:

```
//The user program that uses the class die
#include <iostream>
#include "die.h"
using namespace std;
int main()        //Line 1
{                 //Line 2
    die die1;     //Line 3
    die die2;     //Line 4

    cout << "Line 5: die1: " << die1.getNum() << endl; //Line 5
    cout << "Line 6: die2: " << die2.getNum() << endl; //Line 6

    die1.roll();  //Line 7
    cout << "Line 8: After rolling die1: "
         << die1.getNum() << endl;                     //Line 8

    die2.roll();  //Line 9
    cout << "Line 10: After rolling die2: "
         << die2.getNum() << endl;                     //Line 10

    cout << "Line 11: The sum of the numbers rolled"
         << " by the dice is: "
         << die1.getNum() + die2.getNum() << endl;     //Line 11
}
```
