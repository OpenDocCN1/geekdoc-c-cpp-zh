
The first and last digits of the bar code are always 1. Removing these leaves 25 digits. If these 25 digits are split into groups of 5 digits each, we have 10100 10100 01010 11000 01001

Next, consider each group of 5 digits. There will always be exactly two 1s in each group of digits. Each digit stands for a number. From left to right, the digits encode the values 7, 4, 2, 1, and 0. Multiply the corresponding value with the digit and compute the sum to get the final encoded digit for the zip code. The table below shows the encoding for 10100.

| Bar Code Digits | 1 | 0 | 1 | 0 | 0 |
|---|---|---|---|---|---|
| Value | 7 | 4 | 2 | 1 | 0 |
| Product of Digit * Value | 7 | 0 | 2 | 0 | 0 |

Zip Code Digit = 7 + 0 + 2 + 0 + 0 = 9

Repeat this for each group of 5 digits and concatenate to get the complete zip code. There is one special value. If the sum of a group of 5 digits is 11, then this represents the digit 0 (this is necessary because with two digits per group it is not possible to represent zero). The zip code for the sample bar code decodes to 99504. Although the POSTNET scheme may seem unnecessarily complex, its design allows machines to detect if errors have been made in scanning the zip code.

Write a zip code class that encodes and decodes 5-digit bar codes used by the U.S. Postal Service on envelopes. The class should have two constructors. The first constructor should input the zip code as an integer, and the second constructor should input the zip code as a bar code string consisting of 0s and 1s, as described above. Although you have two ways to input the zip code, internally, the class should store the zip code using only one format (you may choose to store it as a bar code string or as a zip code number). The class should also have at least two public member functions, one to return the zip code as an integer, and the other to return the zip code in bar code format as a string. All helper functions should be declared private. Embed your class definition in a suitable test program. Your program should print an error message if an invalid bar code is passed to the constructor.

14. Consider a class Movie that contains information about a movie. The class has the following attributes:
- The movie name
- The MPAA rating (for example, G, PG, PG-13, R)
- The number of people that have rated this movie as a 1 (Terrible)
- The number of people that have rated this movie as a 2 (Bad)
- The number of people that have rated this movie as a 3 (OK)
- The number of people that have rated this movie as a 4 (Good)
- The number of people that have rated this movie as a 5 (Great)

Implement the class with accessor and mutator functions for the movie name and MPAA rating. Write a function addRating() that takes an integer as an input parameter. The function should verify that the parameter is a number between 1 and 5, and if so, increment the number of people rating the movie that match the input parameter. For example, if 3 is the input parameter, then the number of people that rated the movie as a 3 should be incremented by 1. Write another function, getAverage, that returns the average value for all of the movie ratings. Finally, add a constructor that allows the programmer to create the object with a specified name and MPAA rating. The number of people rating the movie should be set to 0 in the constructor.

Test the class by writing a main function that creates at least two movie objects, adds at least five ratings for each movie, and outputs the movie name, MPAA rating, and average rating for each movie object.

## Friends, Overloaded Operators, and Arrays in Classes 11

- 11.1 FRIEND FUNCTIONS 602
- Programming Example: An Equality Function 602
- Friend Functions 606
- Programming Tip: Define Both Accessor Functions and Friend Functions 606
- Programming Tip: Use Both Member and Nonmember Functions 610
- Programming Example: Money Class (Version 1) 610
- Implementation of digit_to_int (Optional) 617
- Pitfall: Leading Zeros in Number Constants 618
- The const Parameter Modifier 620
- Pitfall: Inconsistent Use of const 621
- 11.2 OVERLOADING OPERATORS 625
- Overloading Operators 626
- Constructors for Automatic Type Conversion 629
- Overloading Unary Operators 631
- Overloading >> and << 632
- 11.3 ARRAYS AND CLASSES 642
- Arrays of Classes 642
- Arrays as Class Members 646
- Programming Example: A Class for a Partially Filled Array 647
- 11.4 CLASSES AND DYNAMIC ARRAYS 649
- Programming Example: A String Variable Class 650
- Destructors 653
- Pitfall: Pointers as Call-by-Value Parameters 656
- Copy Constructors 657
- Overloading the Assignment Operator 662

## INTRODUCTION

This chapter teaches you more techniques for defining functions and operators for classes, including overloading common operators such as *, +, and / so that they can be used with the classes you define in the same way that they are used with the predefined types such as int and double.

## PREREQUISITES

This chapter uses material from Chapters 2 through 10.

## 11.1 FRIEND FUNCTIONS

> Trust your friends.
> COMMON ADVICE

Until now we have implemented class operations, such as input, output, accessor functions, and so forth, as member functions of the class, but for some operations, it is more natural to implement the operations as ordinary (nonmember) functions. In this section, we discuss techniques for defining operations on objects as nonmember functions. We begin with a simple example.

### PROGRAMMING EXAMPLE An Equality Function

In Chapter 10, we developed a class called DayOfYear that records a date, such as January 1 or July 4, that might be a holiday or birthday or some other annual event. We gave progressively better versions of the class. The final version was produced in Self-Test Exercise 23 of Chapter 10. In Display 11.1, we repeat this final version of the class DayOfYear and have enhanced the class one more time by adding a function called equal that can test two objects of type DayOfYear to see if their values represent the same date.

### DISPLAY 11.1 Equality Function (part 1 of 3)

```
1 //Program to demonstrate the function equal. The class DayOfYear
2 //is the same as in Self-Test Exercises 23-24 in Chapter 10.
3 #include <iostream>
4 using namespace std;
5
6 class DayOfYear
7 {
8 public:
9     DayOfYear(int the_month, int the_day);
10   //Precondition: the_month and the_day form a
11   //possible date. Initializes the date according
12   //to the arguments.
13
14    DayOfYear( );
15    //Initializes the date to January first.
16
17    void input( );
18
19    void output( );
20
21    int get_month( );
22    //Returns the month, 1 for January, 2 for February, etc.
23
24    int get_day( );
25    //Returns the day of the month.
26
27 private:
28    void check_date( );
29    int month;
30    int day;
31 };
32
33 bool equal(DayOfYear date1, DayOfYear date2);
34 //Precondition: date1 and date2 have values.
35 //Returns true if date1 and date2 represent the same date;
36 //otherwise, returns false.
37
38 int main( )
39 {
40    DayOfYear today, bach_birthday(3, 21);
41
42    cout << "Enter today's date:\n";
43    today.input( );
44    cout << "Today's date is ";
45    today.output( );
46    cout << "]. S. Bach's birthday is ";
```

### DISPLAY 11.1 Equality Function (part 2 of 3)

```
41 bach_birthday.output();
42
43 if (equal(today, bach_birthday))
44 cout << "Happy Birthday Johann Sebastian!\n";
45 else
46 cout << "Happy Unbirthday Johann Sebastian!\n";
47 return 0;
48 }
49
50 bool equal(DayOfYear date1, DayOfYear date2)
51 {
52 return ( date1.get_month() == date2.get_month() &&
53 date1.get_day() == date2.get_day() );
54 }
55
56 DayOfYear::DayOfYear(int the_month, int the_day)
57 : month(the_month), day(the_day)
58 {
59 check_date();
60 }
61
62 int DayOfYear::get_month()
63 {
64 return month;
65 }
66
67 int DayOfYear::get_day()
68 {
69 return day;
70 }
71
72 //Uses iostream:
73 void DayOfYear::input( )
74 {
75 cout << "Enter the month as a number: ";
76 cin >> month;
77 cout << "Enter the day of the month: ";
78 cin >> day;
79 }
80
81 //Uses iostream:
82 void DayOfYear::output( )
83 {
84 cout << "month = " << month
85 << ", day = " << day << endl;
86 }
```

> Omitted function and constructor definitions are as in Chapter 10. Self-Test Exercises 14 and 24, but those details are not needed for what we are doing here.
