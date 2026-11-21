
## DISPLAY 10.4 Class with Private Members (part 1 of 2)

```cpp
//Program to demonstrate the class DayOfYear.
#include <iostream>
using namespace std;
class DayOfYear
{
public:
    void input( );
    void output( );
    void set(int new_month, int new_day);
    //Precondition: new_month and new_day form a possible date.
    //Postcondition: The date is reset according to the arguments.
    int get_month( );
    //Returns the month, 1 for January, 2 for February, etc.
    int get_day( );
    //Returns the day of the month.
private:
    void check_date( );
    int month;
    int day;
};
int main( )
{
    DayOfYear today, bach_birthday;
    cout << "Enter today's date:\n";
    today.input( );
    cout << "Today's date is ";
    today.output( );
    bach_birthday.set(3, 21);
    cout << "J. S. Bach's birthday is ";
    bach_birthday.output( );
    if (today.get_month( ) == bach_birthday.get_month( ) &&
        today.get_day( ) == bach_birthday.get_day( ))
        cout << "Happy Birthday Johann Sebastian!\n";
    else
        cout << "Happy Unbirthday Johann Sebastian!\n";
    return 0;
}
//Uses iostream:
void DayOfYear::input( )
{
    cout << "Enter the month as a number: ";
```

This is an improved version of the class DayOfYear that we gave in Display 10.3.

- Private member function
- Private member variables

## DISPLAY 10.4 Class with Private Members (part 2 of 2)

```
42     cin >> month;
43     cout << "Enter the day of the month: ";
44     cin >> day;
45     check_date();
46 }
47
```

Private members may be used in member function definitions (but not elsewhere).

```
48 void DayOfYear::output( )
   <The rest of the definition of DayOfYear::output is
   given in Display 10.3.>
```

A better definition of the input would ask the user to reenter the date if the user enters an incorrect date.

```
49 void DayOfYear::set(int new_month, int new_day)
50 {
51     month = new_month;
52     day = new_day;
53     check_date();
54 }
55
56
```

The member function check_date does not check for all illegal dates, but it would be easy to make the check complete by making it longer. See Self-Test Exercise 14.

```
57 void DayOfYear::check_date( )
58 {
59     if ((month < 1) || (month > 12) || (day < 1) || (day > 31))
60     {
61         cout << "Illegal date. Aborting program.\n";
62         exit(1);
63     }
64 }
65
```

The function exit is discussed in Chapter 6. It ends the program.

```
66 int DayOfYear::get_month( )
67 {
68     return month;
69 }
70
71 int DayOfYear::get_day( )
72 {
73     return day;
74 }
```

## Sample Dialogue

```
Enter today's date:
Enter the month as a number: 3
Enter the day of the month: 21
Today's date is month = 3, day = 21
J. S. Bach's birthday is month = 3, day = 21
Happy Birthday Johann Sebastian!
```

directly reference any of its member variables. Notice the line in the definition of the class DayOfYear that contains the keyword private. All the member variables that are listed after this line are private members, which means that they cannot be directly accessed in the program except within the definition of a member function. If you try to access one of these member variables in the main part of your program or in the definition of some function that is not a member function of this particular class, the compiler will give you an error message. If you insert the keyword private and a colon in the list of member variables and member functions, all the members that follow the label private: will be private members. The variables that follow the label private: will be private member variables, and the functions that follow it will be private member functions.

All the member variables for the class DayOfYear defined in Display 10.4 are private members. A private member variable may be used in the definition of any of the member functions, but nowhere else. For example, with this changed definition of the class DayOfYear, the following two assignments are no longer permitted in the main part of the program:

```
DayOfYear today; //This line is OK.
today.month = 12; //ILLEGAL
today.day = 25; //ILLEGAL
```

Any reference to these private variables is illegal (except in the definition of member functions). Since this new definition makes month and day private member variables, the following are also illegal in the main part of any program that declares today to be of type DayOfYear:

```
cout << today.month; //ILLEGAL
cout << today.day; //ILLEGAL
if (today.month == 1) //ILLEGAL
    cout << "January"; //ILLEGAL
```

Once you make a member variable private, there is then no way to change its value (or to reference the member variable in any other way) except by using one of the member functions. This is a severe restriction, but it is usually a wise restriction to impose. Programmers find that it usually makes their code easier to understand and easier to update if they make all member variables private.

It may seem that the program in Display 10.4 does not really disallow direct access to the private member variables, since they can be changed using the member function DayOfYear::set, and their values can be discovered using the member functions DayOfYear::get_month and DayOfYear::get_day. While that is almost true for the program in Display 10.4, it might not be so true if we changed the implementation of how we represented the month and/or day in our dates. For example, suppose we change the type definition of DayOfYear to the following:

```
class DayOfYear
{
public:
void input();
void output();
void set(int new_month, int new_day);
//Precondition: new_month and new_day form a possible date.
//Postcondition: The date is reset according to the
//arguments.
int get_month();
//Returns the month, 1 for January, 2 for February, etc.
int get_day();
//Returns the day of the month.
private:
void check_date();
char first_letter; //of month
char second_letter; //of month
char third_letter; //of month
int day;
};
```

It would then be slightly more difficult to define the member functions, but they could be redefined so that they would behave exactly as they did before. For example, the definition of the function get_month might start as follows:

```
int DayOfYear::get_month()
{
if (first_letter == 'J' && second_letter == 'a'
&& third_letter == 'n')
return 1;
if (first_letter == 'F' && second_letter == 'e'
&& third_letter == 'b')
return 2;
...
```

This approach would be rather tedious, but not difficult.

Also notice that the member functions DayOfYear::set and DayOfYear::input check to make sure the member variables month and day are set to legal values. This is done with a call to the member function DayOfYear::check_date. If the member variables month and day were public instead of private, then these member variables could be set to any values, including illegal values. By making the member variables private and manipulating them only via member functions, we can ensure that the member variables are never set to illegal or meaningless values. (In Self-Test Exercise 14 you are asked to redefine the member function DayOfYear::check_date so that it does a complete check for illegal dates.)

It is also possible to make a member function private. Like a private member variable, a private member function can be used in the definition of any other member function, but nowhere else, such as in the main part of a program that uses the class type. For example, the member function DayOfYear::check_date in Display 10.4 is a private member function. The normal practice is to make a member function private if you only expect to use that member function as a helping function in the definitions of the member functions.

The keyword public is used to indicate public members the same way that the keyword private is used to indicate private members. For example, for the class DayOfYear defined in Display 10.4, all the member functions except DayOfYear::check_date are public members (and all the member variables are private members). A public member can be used in the main body of your program or in the definition of any function, even a nonmember function.

You can have any number of occurrences of public and private in a class definition. Every time you insert the label `public:`

the list of members changes from private to public. Every time you insert the label `private:`

the list of members changes back to being private members. For example, the member function do_something_else and the member variable more_stuff in the following structure definition are private members, while the other four members are all public:

```
class SampleClass
{
public:
    void do_something();
    int stuff;
private:
    void do_something_else();
    char more_stuff;
public:
    double do_yet_another_thing();
    double even_more_stuff;
};
```

If you list members at the start of your class definition and do not insert either public: or private: before these first members, then they will be private members. However, it is a good idea to always explicitly label each group of members as either public or private.

![](img/5a11fc34633840a56950175c34ea4b9c_595_0.png)
