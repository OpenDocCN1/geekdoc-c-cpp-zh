
die1.roll(); //Line 12
die2.roll(); //Line 13

cout << "Line 14: After again rolling, the sum of "
     << "the numbers rolled is: "
     << die1.getNum() + die2.getNum() << endl; //Line 14

return 0; //Line 15
}//end main //Line 16

### Sample Run:

```
Line 5: die1: 1
Line 6: die2: 1
Line 8: After rolling die1: 2
Line 10: After rolling die2: 6
Line 11: The sum of the numbers rolled by the dice is: 8
Line 14: After again rolling, the sum of the numbers rolled is: 5
```

The preceding program works as follows. The statements in Lines 3 and 4 create the objects die1 and die2, and using the default constructor set both dice to 1. The statements in Lines 5 and 6 output the number of both dice. The statement in Line 7 rolls die1 and the statement in Line 8 outputs the number rolled. Similarly, the statement in Line 9 rolls die2 and the statement in Line 10 outputs the number rolled. The statement in Line 11 outputs the sum of the numbers rolled by die1 and die2. The statements in Lines 12 and 13 again rolls both dice and the statement in Line 14 outputs the sum of the numbers rolled.

The class personType that is designed in Example 10-10 is very useful; we will use this class in subsequent chapters.

## EXAMPLE 10-10

The most common attributes of a person are the person's first and last name. The typical operations on a person's name are to set the name and print the name. The following statements define a class with these properties.

```
#include <string>

using namespace std;

class personType
{
public:
    void print() const;
    //Function to output the first name and last name
    //in the form firstName lastName.
    void setName(string first, string last);
    //Function to set firstName and lastName according
    //to the parameters.
    //Postcondition: firstName = first; lastName = last;

    string getFirstName() const;
    //Function to return the first name.
    //Postcondition: The value of firstName is returned.

    string getLastName() const;
    //Function to return the last name.
    //Postcondition: The value of lastName is returned.

    personType(string first = "", string last = "");
    //Constructor
    //Sets firstName and lastName according to the parameters.
    //The default values of the parameters are null strings.
    //Postcondition: firstName = first; lastName = last;

private:
    string firstName; //variable to store the first name
    string lastName; //variable to store the last name
};
```

Figure 10-11 shows the UML class diagram of the class personType.

![](img/aa84ba351d82a9d82a66bc1df372151c_744_0.png)

FIGURE 10-11 UML class diagram of the class personType

We now give the definitions of the member functions of the class personType.

```
void personType::print() const
{
    cout << firstName << " " << lastName;
}

void personType::setName(string first, string last)
{
    firstName = first;
    lastName = last;
}

string personType::getFirstName() const
{
    return firstName;
}

string personType::getLastName() const
{
    return lastName;
}

//constructor
personType::personType(string first, string last)
{
    firstName = first;
    lastName = last;
}
```

## EXAMPLE 10-11

In this example, we design and implement a class to manipulate an integer. Consider the integer 90237104628012645. Some of the operations that can be performed on this integer are: count the number of even digits, odd digits, and zeros; find the sum of the digits; reverse the digits; split the number in the block of three-digit numbers; and find the sum of these numbers. The following class defines some of these operations.

```
class integerManipulation
{
public:
    void setNum(long long n);
    //Function to set num.
    //Postcondition: num = n;

    long long getNum();
    //Function to return num.
    //Postcondition: The value of num is returned.

    void reverseNum();
    //Function to reverse the digits of num.
    //Postcondition: revNum is set to num with digits in
    //    the reverse order.

    void classifyDigits();
    //Function to count the even, odd, and zero digits of num.
    //Postcondition: evensCount = the number of even digits in num.
    //    oddsCount = the number of odd digits in num.
    //    zerosCount = the number of zeros in num.

    int getEvensCount();
    //Function to return the number of even digits in num.
    //Postcondition: The value of evensCount is returned.

    int getOddsCount();
    //Function to return the number of odd digits in num.
    //Postcondition: The value of oddsCount is returned.

    int getZerosCount();
    //Function to return the number of zeros in num.
    //Postcondition: The value of zerosCount is returned.

    int sumDigits();
    //Function to return the sum of the digits of num.
    //Postcondition: The sum of the digits is returned.

    integerManipulation(long long n = 0);
    //Constructor with a default parameter.
    //The instance variable num is set according to the parameter,
    //and other instance variables are set to zero.
    //The default value of num is 0;
    //Postcondition: num = n; revNum = 0; evensCount = 0;
    // oddsCount = 0; zerosCount = 0;

private:
    long long num;
    long long revNum;
    int evensCount;
    int oddsCount;
    int zerosCount;
}
```

The definition of some of the member functions are:

```
void integerManipulation::setNum(long long n)
{
    num = n;
}

long long integerManipulation::getNum()
{
    return num;
}

void integerManipulation::reverseNum()
{
    cout << "See Programming Exercise 6 in Chapter 6." << endl;
}

void integerManipulation::classifyDigits()
{
    long long temp;

    temp = abs(num);

    int digit;

    while (temp != 0)
    {
        digit = temp - (temp / 10) * 10;
        temp = temp / 10;

        if (digit % 2 == 0)
        {
           evensCount++;
           if (digit == 0)
              zerosCount++;
        }
        else
           oddsCount++;
    }
}

int integerManipulation::getEvensCount()
{
   return evensCount;
}

int integerManipulation::getOddsCount()
{
   return oddsCount;
}

int integerManipulation::getZerosCount()
{
   return zerosCount;
}

int integerManipulation::sumDigits()
{
   cout << "See Programming Exercise 1 in Chapter 5." << endl;
   return 0;
}

integerManipulation::integerManipulation(long long n)
{
   num = n;
   revNum = 0;
   evensCount = 0;
   oddsCount = 0;
   zerosCount = 0;
}
```

The following program shows how to use this class in a program.

```
//The user program that uses the class integerManipulation
#include <iostream>
#include "integerManipulation.h"
using namespace std;
int main()             //Line 1
{                      //Line 2
   integerManipulation number;   //Line 3
   long long num;         //Line 4
   cout << "Enter an integer: "; //Line 5
   cin >> num; //Line 6
   cout << endl; //Line 7
   number.setNum(num); //Line 8
   number.classifyDigits(); //Line 9
   cout << "number.getNum() == " << "------" << endl
        << "The number of even digits: "
        << number.getEvensCount() << endl
        << "The number of zeros: "
        << number.getZerosCount() << endl
        << "The number of odd digits: "
        << number.getOddsCount() << endl; //Line 10
   return 0; //Line 11
} //end main //Line 12
```

### Sample Run: In this sample run, the user input is shaded.

```
Enter an integer: 90237104628012645
90237104628012645-------
The number of even digits: 11
The number of zeros: 3
The number of odd digits: 6
```

Programming Exercise 21, at the end of this chapter, asks you to write the definition of the functions of the class integerManipulation that are not given.

## Static Members of a Class

### NOTE This section may be skipped without any loss of continuation.

In Chapter 6, we described two types of variables: automatic and static. Recall that if a local variable of a function is static, it exists between function calls. Similar to static variables, a class can have static members: functions, or variables. Let us note the following about the static members of a class:

- If a function of a class is static, in the class definition it is declared using the keyword static in its heading.
- If a member variable of a class is static, it is declared using the keyword static, as discussed in Chapter 6 and also illustrated in Example 10-12.
