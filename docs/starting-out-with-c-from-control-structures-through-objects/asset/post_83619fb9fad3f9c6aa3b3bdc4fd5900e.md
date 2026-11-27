
## Contents of DateTime.cpp

```
1 // Implementation file for the DateTime class
2 #include <iostream>
3 #include <string>
4 #include "DateTime.h"
5 using namespace std;
6
7 /**********************************************************************
8 // Default constructor
9 // Note that this constructor does nothing other *
10 // than call default base class constructors. *
11 ************************************************************************/
12 DateTime::DateTime() : Date(), Time()
13 {
14 }
15 /**********************************************************************
16 // Constructor
17 // Note that this constructor does nothing other *
18 // than call base class constructors. *
19 ************************************************************************/
20 DateTime::DateTime( int dy, int mon, int yr, int hr, int mt, int sc ) :
21 Date(dy, mon, yr), Time(hr, mt, sc)
22 {
23 }
24 /**********************************************************************
25 // The showDateTime member function displays the *
26 // date and the time. *
27 ************************************************************************/
28 void DateTime::showDateTime() const
29 {
30 // Display the date in the form MM/DD/YYYY.
31 cout << getMonth() << "/" << getDay() << "/" << getYear() << " ";
32 // Display the time in the form HH:MM:SS.
33 cout << getHour() << ":" << getMin() << ":" << getSec() << endl;
34 }
```

The class has two constructors: a default constructor and a constructor that accepts arguments for each component of a date and time. Let's look at the function header for the default constructor, in line 12:

```
DateTime::DateTime() : Date(), Time()
```

After the DateTime constructor's parentheses is a colon, followed by calls to the Date constructor and the Time constructor. The calls are separated by a comma. When using multiple inheritance, the general format of a derived class's constructor header is

```
DerivedClassName( ParameterList ) : BaseClassName( ArgumentList ),
BaseClassName( ArgumentList )[ , ... ]
```

Look at the function header for the second constructor, which appears in lines 20 and 21:

```
DateTime::DateTime( int dy, int mon, int yr, int hr, int mt, int sc ) :
Date(dy, mon, yr), Time(hr, mt, sc)
```

This DateTime constructor accepts arguments for the day (dy), month (mon), year (yr), hour (hr), minute (mt), and second (sc). The dy, mon, and yr parameters are passed as arguments to the Date constructor. The hr, mt, and sc parameters are passed as arguments to the Time constructor.

The order that the base class constructor calls appear in the list does not matter. They are always called in the order of inheritance. That is, they are always called in the order they are listed in the first line of the class declaration. Here is line 9 from the DateTime.h file:

```
class DateTime : public Date, public Time
```

Because Date is listed before Time in the DateTime class declaration, the Date constructor will always be called first. If the classes use destructors, they are always called in reverse order of inheritance. Program 15-18 shows these classes in use.

## Program 15-18

```
1 // This program demonstrates a class with multiple inheritance.
2 #include "DateTime.h"
3 using namespace std;
4
5 int main()
6 {
7 // Define a DateTime object and use the default
8 // constructor to initialize it.
9 DateTime emptyDay;
10
11 // Display the object's date and time.
12 emptyDay.showDateTime();
13
14 // Define a DateTime object and initialize it
15 // with the date 2/4/1960 and the time 5:32:27.
16 DateTime pastDay(2, 4, 1960, 5, 32, 27);
17
18 // Display the object's date and time.
19 pastDay.showDateTime();
20
21 return 0;
}
```

## Program Output

```
1/1/1900 0:0:0
4/2/1960 5:32:27
```

> NOTE: It should be noted that multiple inheritance opens the opportunity for a derived class to have ambiguous members. That is, two base classes may have member variables or functions of the same name. In situations like these, the derived class should always redefine or override the member functions. Calls to the member functions of the appropriate base class can be performed within the derived class using the scope resolution operator (::). The derived class can also access the ambiguously named member variables of the correct base class using the scope resolution operator. If these steps aren't taken, the compiler will generate an error when it can't tell which member is being accessed.

## Checkpoint

myprogramminglab www.myprogramminglab.com

15.16 Does the following diagram depict multiple inheritance or a chain of inheritance?

![](img/cb50af9c16179642c9b2f83307a76847_960_0.png)

15.17 Does the following diagram depict multiple inheritance or a chain of inheritance?

![](img/cb50af9c16179642c9b2f83307a76847_960_1.png)

15.18 Examine the following classes. The table lists the variables that are members of the Third class (some are inherited). Complete the table by filling in the access specification each member will have in the Third class. Write “inaccessible” if a member is inaccessible to the Third class.

```
class First
{
   private:
      int a;
   protected:
      double b;
   public:
      long c;
};

class Second : protected First
{
   private:
      int d;
   protected:
      double e;
   public:
      long f;
};
```

| Member Variable | Access Specification in Third Class |
|---|---|
| a | |
| b | |
| c | |
| d | |
| e | |
| f | |
| g | |
| h | |
| i | |

```
class Third : public Second
{
    private:
        int g;
    protected:
        double h;
    public:
        long i;
};
```

15.19 Examine the following class declarations:

```
class Van
{
    protected:
        int passengers;
    public:
        Van(int p)
        { passengers = p; }
};
```

```
class FourByFour
{
    protected:
        double cargoWeight;
    public:
        FourByFour(float w)
        { cargoWeight = w; }
};
```

Write the declaration of a class named sportUtility. The class should be
derived from both the Van and FourByFour classes above. (This should be a case
of multiple inheritance, where both Van and FourByFour are base classes.)

## Review Questions and Exercises

### Short Answer

- 1. What is an “is a” relationship?
- 2. A program uses two classes: Dog and Poodle. Which class is the base class and which is the derived class?
- 3. How does base class access specification differ from class member access specification?
- 4. What is the difference between a protected class member and a private class member?
- 5. Can a derived class ever directly access the private members of its base class?
- 6. Which constructor is called first, that of the derived class or the base class?
- 7. What is the difference between redefining a base class function and overriding a base class function?
- 8. When does static binding take place? When does dynamic binding take place?
- 9. What is an abstract base class?
- 10. A program has a class Potato, which is derived from the class Vegetable, which is derived from the class Food. Is this an example of multiple inheritance? Why or why not?
- 11. What base class is named in the line below?

```
class Pet : public Dog
```

- 12. What derived class is named in the line below?

```
class Pet : public Dog
```

- 13. What is the class access specification of the base class named below?

```
class Pet : public Dog
```

- 14. What is the class access specification of the base class named below?

```
class Pet : public Fish
```

- 15. Protected members of a base class are like ______ members, except they may be accessed by derived classes.

- 16. Complete the table below by filling in private, protected, public, or inaccessible in the right-hand column:

| In a private base class, this base class MEMBER access specification... | ...becomes this access specification in the derived class. |
|---|---|
| private | |
| protected | |
| public | |

- 17. Complete the table on the next page by filling in private, protected, public, or inaccessible in the right-hand column:
