
## Find the Error

Each of the following class declarations has errors. Locate as many as you can.

```
59. class Box
{
   private:
   double width;
   double length;
   double height;
   public:
   Box()
   { width = w; length = 1; height = h; }
   Box( Box b ) // Copy constructor
   { width = b.width;
      length = b.length;
      height = b.height; }
   ... Other member functions follow ...
};
```

```
60. class Circle
{
   private:
   double diameter;
   int centerX;
   int centerY;
   public:
   Circle(double d, int x, int y)
   { diameter = d; centerX = x; centerY = y; }
   // Overloaded operator
   void Circle=( Circle &right)
   { diameter = right.diameter;
      centerX = right.centerX;
      centerY = right.centerY; }
   ... Other member functions follow ...
};
```

```
61. class Point
{
   private:
   int xCoord;
   int yCoord;
   public:
   Point ( int x, int y)
   { xCoord = x; yCoord = y; }
   // Overloaded + operator
   void operator+( const &Point right)
   { xCoord += right.xCoord;
      yCoord += right.yCoord;
   }
   ... Other member functions follow ...
};
```

## Programming Challenges

Visit www.myprogramminglab.com to complete many of these Programming Challenges online and get instant feedback.

### 1. Numbers Class

Design a class Numbers that can be used to translate whole dollar amounts in the range 0 through 9999 into an English description of the number. For example, the number 713 would be translated into the string seven hundred thirteen, and 8203 would be translated into eight thousand two hundred three. The class should have a single integer member variable:

```
int number;
```

and a static array of string objects that specify how to translate key dollar amounts into the desired format. For example, you might use static strings such as

```
string lessThan20[20] = {"zero", "one", ..., "eighteen", "nineteen"};
string hundred = "hundred";
string thousand = "thousand";
```

The class should have a constructor that accepts a nonnegative integer and uses it to initialize the Numbers object. It should have a member function print() that prints the English description of the Numbers object. Demonstrate the class by writing a main program that asks the user to enter a number in the proper range and then prints out its English description.

### 2. Day of the Year

Assuming that a year has 365 days, write a class named DayOfYear that takes an integer representing a day of the year and translates it to a string consisting of the month followed by day of the month. For example,

- Day 2 would be January 2.
- Day 32 would be February 1.
- Day 365 would be December 31.

The constructor for the class should take as parameter an integer representing the day of the year, and the class should have a member function print() that prints the day in the month-day format. The class should have an integer member variable to represent the day, and should have static member variables holding string objects that can be used to assist in the translation from the integer format to the month-day format.

Test your class by inputting various integers representing days and printing out their representation in the month-day format.

### 3. Day of the Year Modification

Modify the DayOfYear class, written in Programming Challenge 2, to add a constructor that takes two parameters: a string object representing the month and an integer in the range 0 through 31 representing the day of the month. The constructor should then initialize the integer member of the class to represent the day specified by the month and day of month parameters. The constructor should terminate the program with an appropriate error message if the number entered for a day is outside the range of days for the month given.

Add the following overloaded operators:

- ++ prefix and postfix increment operators. These operators should modify the DayOfYear object so that it represents the next day. If the day is already the end of the year, the new value of the object will represent the first day of the year
- -- prefix and postfix decrement operators. These operators should modify the DayOfYear object so that it represents the previous day. If the day is already the first day of the year, the new value of the object will represent the last day of the year.

### 4. NumDays Class

Design a class called NumDays. The class's purpose is to store a value that represents a number of work hours and convert it to a number of days. For example, 8 hours would be converted to 1 day, 12 hours would be converted to 1.5 days, and 18 hours would be converted to 2.25 days. The class should have a constructor that accepts a number of hours, as well as member functions for storing and retrieving the hours and days. The class should also have the following overloaded operators:

- + Addition operator. When two NumDays objects are added together, the overloaded + operator should return the sum of the two objects' hours members.
- - **Subtraction operator**: When one NumDays object is subtracted from another, the overloaded - operator should return the difference of the two objects’ hours members.
- - **Prefix and postfix increment operators**: These operators should increment the number of hours stored in the object. When incremented, the number of days should be automatically recalculated.
- - **Prefix and postfix decrement operators**: These operators should decrement the number of hours stored in the object. When decremented, the number of days should be automatically recalculated.

### 5. Time Off

**NOTE:** This assignment assumes you have already completed Programming Challenge 4.

Design a class named TimeOff. The purpose of the class is to track an employee’s sick leave, vacation, and unpaid time off. It should have, as members, the following instances of the NumDays class described in Programming Challenge 4:

- - **maxSickDays**: A NumDays object that records the maximum number of days of sick leave the employee may take.
- - **sickTaken**: A NumDays object that records the number of days of sick leave the employee has already taken.
- - **maxVacation**: A NumDays object that records the maximum number of days of paid vacation the employee may take.
- - **vacTaken**: A NumDays object that records the number of days of paid vacation the employee has already taken.
- - **maxUnpaid**: A NumDays object that records the maximum number of days of unpaid vacation the employee may take.
- - **unpaidTaken**: A NumDays object that records the number of days of unpaid leave the employee has taken.

Additionally, the class should have members for holding the employee’s name and identification number. It should have an appropriate constructor and member functions for storing and retrieving data in any of the member objects.

**Input Validation:** Company policy states that an employee may not accumulate more than 240 hours of paid vacation. The class should not allow the maxVacation object to store a value greater than this amount.

### 6. Personnel Report

**NOTE:** This assignment assumes you have already completed Programming Challenges 4 and 5.

Write a program that uses an instance of the TimeOff class you designed in Programming Challenge 5. The program should ask the user to enter the number of months an employee has worked for the company. It should then use the TimeOff object to calculate and display the employee’s maximum number of sick leave and vacation days. Employees earn 12 hours of vacation leave and 8 hours of sick leave per month.
