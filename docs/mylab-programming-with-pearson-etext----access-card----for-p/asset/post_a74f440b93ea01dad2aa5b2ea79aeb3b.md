
## Friend Functions

A friend function of a class is an ordinary function except that it has access to the private members of objects of that class. To make a function a friend of a class, you must list the function declaration for the friend function in the class definition. The function declaration is preceded by the keyword friend. The function declaration may be placed in either the private section or the public section, but it will be a public function in either case, so it is clearer to list it in the public section.

### SYNTAX (of a class definition with friend functions)

```cpp
class Class_Name
{
public:
    friend Declaration_for_Friend_Function_1
    friend Declaration_for_Friend_Function_2
    .
    .
    .
    Member_Function_Declarations
private:
    Private_Member_Declarations
};
```

### EXAMPLE

```cpp
class FuelTank
{
public:
    friend double need_to_fill(FuelTank tank);
    //Precondition: Member variables of tank have values.
    //Returns the number of liters needed to fill tank.
    FuelTank(double the_capacity, double the_level);
    FuelTank();
    void input();
    void output();
private:
    double capacity;//in liters
    double level;
};
```

A friend function is not a member function. A friend function is defined and called the same way as an ordinary function. You do not use the dot operator in a call to a friend function and you do not use a type qualifier in the definition of a friend function.

### PROGRAMMING TIP Use Both Member and Nonmember Functions

Member functions and friend functions serve a very similar role. In fact, sometimes it is not clear whether you should make a particular function a friend of your class or a member function of the class. In most cases, you can make a function either a member function or a friend and have it perform the same task in the same way. There are, however, places where it is better to use a member function and places where it is better to use a friend function (or even a plain old function that isn't a friend, like the version of equal! in Display 11.1). A simple rule to help you decide between member functions and nonmember functions is the following:

- Use a member function if the task being performed by the function involves only one object.

- Use a nonmember function if the task being performed involves more than one object. For example, the function equal! in Display 11.1 (and Display 11.2) involves two objects, so we made it a nonmember (friend) function.

Whether you make a nonmember function a friend function or use accessor and mutator functions is a matter of efficiency and personal taste. As long as you have enough accessor and mutator functions, either approach will work.

The choice of whether to use a member or nonmember function is not always as simple as the above two rules. With more experience, you will discover situations in which it pays to violate those rules. A more accurate but harder to understand rule is to use member functions if the task is intimately related to a single object; use a nonmember function when the task involves more than one object and the objects are used symmetrically. However, this more accurate rule is not clear-cut, and the two simple rules given above will serve as a reliable guide until you become more sophisticated in handling objects.

### PROGRAMMING EXAMPLE Money Class (Version 1)

Display 11.3 contains the definition of a class called Money, which represents amounts of U.S. currency. The value is implemented as a single integer value that represents the amount of money as if it were converted to all pennies. For example, $9.95 would be stored as the value 995. Since we use an integer to represent the amount of money, the amount is represented as an exact quantity. We did not use a value of type double because values of type double are stored as approximate values and we want our money amounts to be exact quantities.

This integer for the amount of money (expressed as all cents) is stored in a member variable named all_cents. We could use int for the type of the member variable all_cents, but with some compilers that would severely limit the amounts of money we could represent. In some implementations of C++, only 2 bytes are used to store the `int` type.1 The result of the 2-byte implementation is that the largest value of type `int` is only slightly larger than 32000, but 32000 cents represents only $320, which is a fairly small amount of money. Since we may want to deal with amounts of money much larger than $320, we have used `long` for the type of the member variable `all_cents`. C++ compilers that implement the `int` type in 2 bytes usually implement the type `long` in 4 bytes. Values of type `long` are integers just like the values of the type `int`, except the 4-byte `long` implementation enables the largest allowable value of type `long` to be much larger than the largest allowable value of type `int`. On most systems the largest allowable value of type `long` is 2 billion or larger. (The type `long` is also called `long int`. The two names `long` and `long int` refer to the same type.)

The class Money has two operations that are friend functions: equal and add (which are defined in Display 11.3). The function add returns a Money object whose value is the sum of the values of its two arguments. A function call of the form equal(amount1, amount2) returns true if the two objects amount1 and amount2 have values that represent equal amounts of money.

Notice that the class Money reads and writes amounts of money as we normally write amounts of money, such as $9.95 or -$9.95. First, consider the member function input (also defined in Display 11.3). That function first reads a single character, which should be either the dollar sign ('$') or the minus sign ('-'). If this first character is the minus sign, then the function remembers that the amount is negative by setting the value of the variable negative to true. It then reads an additional character, which should be the dollar sign. On the other hand, if the first symbol is not '-', then negative is set equal to false. At this point the negative sign (if any), and the dollar sign have been read. The function input then reads the number of dollars as a value of type long and places the number of dollars in the local variable named dollars. After reading the dollars part of the input, the function input reads the remainder of the input as values of type char; it reads in three characters, which should be a decimal point and two digits.

(You might be tempted to define the member function input so that it reads the decimal point as a value of type char and then reads the number of cents as a value of type int. This is not done because of the way that some C++ compilers treat leading zeros. As explained in the Pitfall section entitled “Leading Zeros in Number Constants,” many compilers still in use do not read numbers with leading zeros as you would like them to, so an amount like $7.09 may be read incorrectly if your C++ code were to read the 09 as a value of type int.)

### DISPLAY 11.3 Money Class—Version 1 (part 1 of 4)

```cpp
//Program to demonstrate the class Money.
#include <iostream>
#include <cstddef>
#include <cctype>
using namespace std;
//Class for amounts of money in U.S. currency.
class Money
{
public:
friend Money add(Money amount1, Money amount2);
//Precondition: amount1 and amount2 have been given values.
//Returns the sum of the values of amount1 and amount2.
friend bool equal(Money amount1, Money amount2);
//Precondition: amount1 and amount2 have been given values.
//Returns true if the amount1 and amount2 have the same value;
//otherwise, returns false.
Money(long dollars, int cents);
//Initializes the object so its value represents an amount with the
//dollars and cents given by the arguments. If the amount is negative,
//then both dollars and cents must be negative.
Money(long dollars);
//Initializes the object so its value represents $dollars.00.
Money( );
//Initializes the object so its value represents $0.00.
double get_value( );
//Precondition: The calling object has been given a value.
//Returns the amount of money recorded in the calling object.
void input(istream& ins);
//Precondition: If ins is a file input stream, then ins has already been
//connected to a file. An amount of money, including a dollar sign, has been
//entered in the input stream ins. Notation for negative amounts is -$100.00.
//Postcondition: The value of the calling object has been set to
//the amount of money read from the input stream ins.
void output(ostream& outs);
//Precondition: If outs is a file output stream, then outs has already been
//connected to a file.
//Postcondition: A dollar sign and the amount of money recorded
//in the calling object have been sent to the output stream outs.
private:
long all_cents;
};
```
