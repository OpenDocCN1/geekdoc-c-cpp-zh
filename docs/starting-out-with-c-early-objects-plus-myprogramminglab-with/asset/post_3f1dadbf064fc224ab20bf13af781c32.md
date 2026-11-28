
{ diameter = right.diameter;
centerX = right.centerX;
centerY = right.centerY; }
... Other member functions follow ...
};

```cpp
C) class Point
{
private:
int xCoord;
int yCoord;
public:
Point (int x, int y)
{ xCoord = x; yCoord = y; }
// Overloaded + operator
void operator+(const Point &Right)
{ xCoord += Right.xCoord;
yCoord += Right.yCoord;
}
... Other member functions follow ...
};
```

```cpp
D) class Box
{
private:
double width;
double length;
double height;
public:
Box(double w = 1, double l, double h)
{ width = w; length = l; height = h; }
// Overloaded prefix ++ operator
void operator++()
{ ++width; ++length; }
// Overloaded postfix ++ operator
void operator++(int)
{width++; length++; }
... Other member functions follow ...
};
```

```cpp
E) class Yard
{
private:
double length;
public:
Yard(double l)
{ length = l; }
// double conversion function
operator double()
{ return length; }
... Other member functions follow ...
};
```

## Fill-in-the-Blank

31. A derived class inherits the ______ of its base class.

32. The base class named in the following line of code is ______.
class Pet : public Dog

33. The derived class named in the following line of code is ______.
class Pet : public Dog

34. In the following line of code, the class access specification for the base class is ______.
class Pet : public Dog

35. In the following line of code, the class access specification for the base class is ______.
class Pet : Fish

36. Protected members of a base class are like ______ members, except they may be accessed by derived classes.

37. Complete the following table by filling in private, protected, public, or inaccessible in the right-hand column:

| In a private base class, this base class MEMBER access specification... | ...becomes this access specification in the derived class. |
|---|---|
| private | |
| protected | |
| public | |

38. Complete the following table by filling in private, protected, public, or inaccessible in the right-hand column:

| In a protected base class, this base class MEMBER access specification... | ...becomes this access specification in the derived class. |
|---|---|
| private | |
| protected | |
| public | |

39. Complete the following table by filling in private, protected, public, or inaccessible in the right-hand column:

| In a public base class, this base class MEMBER access specification... | ...becomes this access specification in the derived class. |
|---|---|
| private | |
| protected | |
| public | |

## Find the Errors

40. When both a base class and a derived class have constructors, the base class's constructor is called _______ (first/last).

41. When both a base class and a derived class have destructors, the base class's destructor is called (first/last).

42. An overridden base class function may be called by a function in a derived class by using the ______ operator.

43. Each of the following class declarations and/or member function definitions has errors. Find as many as you can.

A) class Car : public Vehicle
{
public:
Car();
~Car();
protected:
int passengers;
};

B) class Truck : public Vehicle
{
private:
double cargoWeight;
public:
Truck();
~Truck();
};

## Soft Skills

44. Your company's software is a market leader, but is proving difficult to maintain because it was written in C without using object-oriented concepts. Customers have identified problems with the software that must be fixed immediately and have pointed out features in competitors' products that they want you to support. The best solution will require a complete OOP redesign and subsequent implementation, but will take three years. Write a memo to company management outlining your recommendation for the course of action the company should pursue.

## Programming Challenges

### 1. Check Writing

Design a class Numbers that can be used to translate whole dollar amounts in the range 0 through 9999 into an English description of the number. For example, the number 713 would be translated into the string seven hundred thirteen, and 8203 would be translated into eight thousand two hundred three.

The class should have a single integer member variable

```cpp
int number;
```

and a collection of static string members that specify how to translate key dollar amounts into the desired format. For example, you might use static strings such as

```cpp
string lessThan20[] =
{"zero", "one", ..., "eighteen", "nineteen" };
string hundred = "hundred";
string thousand = "thousand";
```

The class should have a constructor that accepts a nonnegative integer and uses it to initialize the Numbers object. It should have a member function print() that prints the English description of the Numbers object. Demonstrate the class by writing a main program that asks the user to enter a number in the proper range and then prints out its English description.

### 2. Day of the Year

Assuming that a year has 365 days, write a class named DayOfYear that takes an integer representing a day of the year and translates it to a string consisting of the month followed by day of the month. For example,

- Day 2 would be January 2
- Day 32 would be February 1
- Day 365 would be December 31.

The constructor for the class should take as parameter an integer representing the day of the year, and the class should have a member function print() that prints the day in the month-day format. The class should have an integer member variable to represent the day and should have static member variables of type string to assist in translation from the integer format to the month-day format.

Test your class by inputting various integers representing days and printing out their representation in the month-day format.

### 3. Day of the Year Modification

Modify the DayOfYear class, written in an earlier Programming Challenge, to add a constructor that takes two parameters: a string representing a month and an integer in the range 0 through 31 representing the day of the month. The constructor should then initialize the integer member of the class to represent the day specified by the month and day of month parameters. The constructor should terminate the program with an appropriate error message if the number entered for a day is outside the range of days for the month given.

Add the following overloaded operators:

- ++ prefix and postfix increment operators. These operators should modify the DayOfYear object so that it represents the next day. If the day is already the end of the year, the new value of the object will represent the first day of the year.
- -- prefix and postfix decrement operators. These operators should modify the DayOfYear object so that it represents the previous day. If the day is already the first day of the year, the new value of the object will represent the last day of the year.

### 4. Number of Days Worked

Design a class called NumDays. The class's purpose is to store a value that represents a number of work hours and convert it to a number of days. For example, 8 hours would be converted to 1 day, 12 hours would be converted to 1.5 days, and 18 hours would be converted to 2.25 days. The class should have a constructor that accepts a number of hours, as well as member functions for storing and retrieving the hours and days. The class should also have the following overloaded operators:

- The addition operator +. The number of hours in the sum of two objects is the sum of the number of hours in the individual objects.
- The subtraction operator -. The number of hours in the difference of two objects X and Y is the number of hours in X minus the number of hours in Y.
- Prefix and postfix increment operators ++. The number of hours in an object is incremented by 1.
- Prefix and postfix decrement operators --. The number of hours in an object is decremented by 1.

### 5. Palindrome Testing

A palindrome is a string that reads the same backward as forward. For example, the words mom, dad, madam and radar are all palindromes. Write a class Pstring that is derived from the STL string class. The Pstring class adds a member function

```cpp
bool isPalindrome() {
```

that determines whether the string is a palindrome. Include a constructor that takes an STL string object as parameter and passes it to the string base class constructor. Test your class by having a main program that asks the user to enter a string. The program uses the string to initialize a Pstring object and then calls isPalindrome() to determine whether the string entered is a palindrome.

You may find it useful to use the subscript operator [] of the string class: if str is a string object and k is an integer, then str[k] returns the character at position k in the string.

### 6. String Encryption

Write a class EncryptableString that is derived from the STL string class. The Encryptable string class adds a member function

```cpp
void encrypt() {
```

That encrypts the string contained in the object by replacing each letter with its successor in the ASCII ordering. For example, the string baa would be encrypted to cbb. Assume that all characters that are part of an EncryptableString object are letters a, ..., z and A, ..., Z, and that the successor of z is a and the successor of Z is A. Test your class with a program that asks the user to enter strings that are then encrypted and printed.

### 7. Corporate Sales

A corporation has six divisions, each responsible for sales to different geographic locations. Design a DivSales class that keeps sales data for a division, with the following members:

- An array with four elements for holding four quarters of sales figures for the division
- A private static variable for holding the total corporate sales for all divisions for the entire year.
