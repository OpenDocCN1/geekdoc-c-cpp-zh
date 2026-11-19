Is this implementation correct? If so, compare it with the implementation in the text; which one is better?

# 14.8 friend Functions and friend Classes

You can define a friend function or a friend class to enable it to access private members in another class.

![](bbox=[0.75, 0.17, 0.82, 0.2])

C++ allows you to overload the stream insertion operator (<<) and the stream extraction operator (>>). These operators must be implemented as friend nonmember functions. This section introduces friend functions and friend classes to prepare you to overload these operators.

Private members of a class cannot be accessed from outside the class. Occasionally, it is convenient to allow some trusted functions and classes to access a class's private members. C++ enables you to use the friend keyword to define friend functions and friend classes so that these trusted functions and classes can access another class's private members.

Listing 14.4 gives an example that defines a friend class.

friend class

# LISTING 14.4 Date.h

```
1 #ifndef DATE_H
2 #define DATE_H
3
4 class Date
5 {
6 public:
7 Date(int year, int month, int day)
8 {
9 this->year = year;
10 this->month = month;
11 this->day = day;
12 }
13
14 friend class AccessDate;
15
16 private:
17 int year;
18 int month;
19 int day;
20 };
21 #endif
```

a friend class

The AccessDate class (line 4) is defined as a friend class. So, you can directly access private data fields year, month, and day from the AccessDate class in Listing 14.5.

# LISTING 14.5 FriendClass.cpp

```
1 #include <iostream>
2 #include "Date.h"
3
4 using namespace std;
5
6 class AccessDate
7 {
8 public:
9 static void p()
10 {
11 Date birthDate(2010, 3, 4);
12 birthDate.year = 2000;
```

header Date1.h

static function

create a Date

modify private data