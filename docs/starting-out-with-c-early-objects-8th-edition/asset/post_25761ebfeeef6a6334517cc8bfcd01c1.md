
As you can see, the first constructor has no parameters. The second constructor has one parameter, but it has a default argument. If an object is defined with no argument list, the compiler will not be able to tell which constructor to execute.

## 7.7 Destructors

CONCEPT: A destructor is a member function that is automatically called when an object is destroyed.

Destructors are public member functions with the same name as the class, preceded by a tilde character (~). For example, the destructor for the `Rectangle` class would be named `~Rectangle`.

Destructors are automatically called when an object is destroyed. In the same way that constructors can be used to set things up when an object is created, destructors are used to perform shutdown procedures when an object ceases to exist. This happens, for example, when a program with an object stops executing or when you return from a function that created an object.

> NOTE: Appendix F shows how to denote a destructor in UML.

Program 7-7 shows a simple class with a constructor and a destructor. It illustrates when each is called during the program’s execution.

```
Program 7-7

1 // This program demonstrates a destructor.
2 #include <iostream>
3 using namespace std;
4
5 class Demo
6 {
7    public:
8       Demo();       // Constructor prototype
9      ~Demo();      // Destructor prototype
10 };
11
12 Demo::Demo()       // Constructor function definition
13 {  cout << "An object has just been defined, so the constructor"
14     << " is running.\n";
15 }
16
17 Demo::~Demo()      // Destructor function definition
18 {  cout << "Now the destructor is running.\n";
19 }
20
```

Program 7-7 (continued)

```
21 int main()
22 {
23 Demo demoObj; // Declare a Demo object;
24
25 cout << "The object now exists, but is about to be destroyed.\n";
26 return 0;
27 }
```

### Program Output

An object has just been defined, so the constructor is running.
The object now exists, but is about to be destroyed.
Now the destructor is running.

In addition to the fact that destructors are automatically called when an object is destroyed, the following points should be mentioned:

- Like constructors, destructors have no return type.
- Destructors cannot accept arguments, so they never have a parameter list.
- Because destructors cannot accept arguments, there can only be one destructor.

Destructors are most useful when working with objects that are dynamically allocated.
You will learn about this in Chapter 10.

## Checkpoint

- 7.5 Briefly describe the purpose of a constructor.
- 7.6 Constructor functions have the same name as the
  A) class
  B) class instance
  C) program
  D) none of the above
- 7.7 A constructor that requires no arguments is called
  A) a default constructor
  B) an inline constructor
  C) a null constructor
  D) none of the above
- 7.8 Assume the following is a constructor:
  ```
  ClassAct::ClassAct(int x)
  {
     item = x;
  }
  ```
  Define a ClassAct object called sally that passes the value 25 to the constructor.
- 7.9 True or false: Like any C++ function, a constructor may be overloaded, providing each constructor has a unique parameter list.
- 7.10 True or false: A class may have a constructor with no parameter list, and an overloaded constructor whose parameters all take default arguments.
- 7.11 A destructor function name always starts with
  A) a number
  B) the tilde character (~)
  C) a data type name
  D) the name of the class
- 7.12 True or false: Just as a class can have multiple constructors, it can also have multiple destructors.
- 7.13 What will the following program display on the screen?

  ```
  #include <iostream>
  using namespace std;

  class Tank
  {
  private:
      int gallons;
  public:
      Tank()
      { gallons = 50; }
      Tank(int gal)
      { gallons = gal; }
      int getGallons()
      { return gallons; }
  };

  int main()
  {   Tank storage1, storage2, storage3(20);

      cout << storage1.getGallons() << endl;
      cout << storage2.getGallons() << endl;
      cout << storage3.getGallons() << endl;
      return 0;
  }
  ```

- 7.14 What will the following program display on the screen?

  ```
  #include <iostream>
  using namespace std;

  class Package
  {
  private:
      int value;
  public:
      Package()
      { value = 7; cout << value << endl; }
      Package(int v)
      { value = v; cout << value << endl; }
      ~Package()
      { cout << "goodbye"<< endl; }
  };

  int main()
  {   Package obj1(4);
      Package obj2;
      return 0;
  }
  ```

## 7.8 Private Member Functions

**CONCEPT:** Private member functions may only be called from a function that is a member of the same class.

Until now all of the class member functions you have seen have been public functions. This means they can be called by code in programs outside the class. Often, however, a class needs functions for internal processing that should not be called by code outside the class. These functions should be made private.

> **NOTE:** Appendix F shows how to denote private and public members in UML.

Program 7-8 shows an example of a class with a private function. The simpleStat class is designed to find and report information, such as the average and the largest number, from a set of non-negative integers sent to it. However, once a number has been received and added to a running total, it is not kept. So the class cannot later determine which number was the biggest. It must do this by examining each number it reads in to see if it is bigger than any number it previously read. The private isNewLargest function does this.

```
// This program uses a private Boolean function to determine if
// a new value sent to it is the largest value received so far.
#include <iostream>
using namespace std;

class SimpleStat
{
   private:
      int largest;       // The largest number received so far
      int sum;           // The sum of the numbers received
      int count;         // How many numbers have been received

   bool isNewLargest(int); // This is a private class function
```

Program 7-8 (continued)

```
   public:

   SimpleStat();           // Default constructor
   bool addNumber(int);
   double getAverage();

   int getLargest()
   {   return largest;   }

   int getCount()
   {   return count;   }
};

// SimpleStat Class Implementation Code

/**********************************************************************
 *  SimpleStat Default Constructor   *
 ************************************************************************/
SimpleStat::SimpleStat()
{
    largest = sum = count = 0;
}

/**********************************************************************
 *  SimpleStat::addNumber            *
 ************************************************************************/
bool SimpleStat::addNumber(int num)
{   bool goodNum = true;
    if (num >= 0)           // If num is valid
    {
        sum += num;         // Add it to the sum
        count++;            // Count it
        if(isNewLargest(num)) // Find out if it is
            largest = num;    // the new largest
    }
    else                    // num is invalid
        goodNum = false;

    return goodNum;
}

/**********************************************************************
 *  SimpleStat::isNewLargest         *
 ************************************************************************/
bool SimpleStat::isNewLargest(int num)
{
    if (num > largest)
        return true;
    else
        return false;
}
```

Program 7-8 (continued)

```

/****************************************************************
 * SimpleStat::getAverage *
 ****************************************************************/
double SimpleStat::getAverage()
{
if (count > 0)
return static_cast<double>(sum) / count;
else
return 0;
}

// Client Program

/****************************************************************
 * main *
 ****************************************************************/
int main()
{
int num;
SimpleStat statHelper;

cout << "Please enter the set of non-negative integer \n";
cout << "values you want to average. Separate them with \n";
cout << "spaces and enter -1 after the last value. \n\n";

cin >> num;
while (num >= 0)
{
statHelper.addNumber(num);
cin >> num;
}
cout << "\nYou entered " << statHelper.getCount() << " values. \n";
cout << "The largest value was " << statHelper.getLargest() << endl;
cout << "The average value was " << statHelper.getAverage() << endl;

return 0;
}
```

### Program Output with Example Input Shown in Bold

Please enter the set of non-negative integer
values you want to average. Separate them with
spaces and enter -1 after the last value.

7 6 8 8 9 7 7 8 9 7 -1[Enter]

You entered 10 values.
The largest value was 9
The average value was 7.6
