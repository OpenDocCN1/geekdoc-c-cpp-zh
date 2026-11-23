
## DISPLAY 10.7 Alternative BankAccount Class Implementation (part 1 of 4)

```
//Demonstrates an alternative implementation of the class BankAccount.
#include <iostream>
#include <cmath>
using namespace std;
//Class for a bank account:
class BankAccount
{
public:
BankAccount(int dollars, int cents, double rate);
//Initializes the account balance to $dollars.cents and
//Initializes the interest rate to rate percent.
BankAccount(int dollars, double rate);
//Initializes the account balance to $dollars.00 and
//Initializes the interest rate to rate percent.
BankAccount( );
//Initializes the account balance to $0.00 and the
//interest rate to 0.0%.
void set(int dollars, int cents, double rate);
//Postcondition: The account balance has been set to $dollars.cents;
//The interest rate has been set to rate percent.
void set(int dollars, double rate);
//Postcondition: The account balance has been set to $dollars.00.
//The interest rate has been set to rate percent.
void update( );
//Postcondition: One year of simple interest has been
//added to the account balance.
double get_balance( );
//Returns the current account balance.
double get_rate( );
//Returns the current account interest rate as a percentage.
void output(ostream& outs);
//Precondition: If outs is a file output stream, then
//outs has already been connected to a file.
//Postcondition: Account balance and interest rate
//have been written to the stream outs.
private:
int dollars_part;
int cents_part;
double interest_rate;
//Expressed as a fraction, for example, 0.057 for 5.7%
```

## DISPLAY 10.7 Alternative BankAccount Class Implementation (part 2 of 4)

```
double fraction(double percent);
//Converts a percentage to a fraction. For example, fraction(50.3)
//returns 0.503.
double percent(double fraction_value);
//Converts a fraction to a percentage. For example, percent(0.503)
//returns 50.3.
};
```

![](img/c90b04008604404dac5baf37159858ca_626_0.png)

```
int main()
{
    BankAccount account1(100, 2.3), account2;
    cout << "account1 initialized as follows:\n";
    account1.output(cout);
    cout << "account2 initialized as follows:\n";
    account2.output(cout);
    account1 = BankAccount(999, 99, 5.5);
    cout << "account1 reset to the following:\n";
    account1.output(cout);
    return 0;
}
```

![](img/c90b04008604404dac5baf37159858ca_626_1.png)

```
BankAccount::BankAccount(int dollars, int cents, double rate)
{
    if ((dollars < 0) || (cents < 0) || (rate < 0))
    {
        cout << "Illegal values for money or interest rate.\n";
        exit(1);
    }
    dollars_part = dollars;
    cents_part = cents;
    interest_rate = fraction(rate);
}
```

![](img/c90b04008604404dac5baf37159858ca_626_2.png)

```
BankAccount::BankAccount(int dollars, double rate)
{
    if ((dollars < 0) || (rate < 0))
    {
        cout << "Illegal values for money or interest rate.\n";
        exit(1);
    }
    dollars_part = dollars;
    cents_part = 0;
    interest_rate = fraction(rate);
}
BankAccount::BankAccount() : dollars_part(0), cents_part(0), interest_rate(0.0)
```

## DISPLAY 10.7 Alternative BankAccount Class Implementation (part 3 of 4)

```
86 {
87 //Body intentionally empty.
88 }
89 
90 double BankAccount::fraction(double percent_value)
91 {
92 return (percent_value/100.0);
93 }
94 //Uses cmath:
95 void BankAccount::update( )
96 {
97 double balance = get_balance( );
98 balance = balance + interest_rate * balance;
99 dollars_part = static_cast<int>(floor(balance));
100 cents_part = static_cast<int>((balance - dollars_part)*100);
101 }
102 
103 double BankAccount::get_balance( )
104 {
105 return (dollars_part + 0.01 * cents_part);
106 }
107 
108 double BankAccount::percent(double fraction_value)
109 {
110 return (fraction_value * 100);
111 }
112 
113 double BankAccount::get_rate( )
114 {
115 return percent(interest_rate);
116 }
117 
118 //Uses iostream:
119 void BankAccount::output(ostream& outs)
120 {
121 outs.setf(ios::fixed);
122 outs.setf(ios::showpoint);
123 outs.precision(2);
124 outs << "Account balance $" << get_balance( ) << endl;
125 outs << "Interest rate %" << get_rate( ) << "%" << endl;
126 }
127 
128 void BankAccount::set(int dollars, int cents, double rate)
129 {
130 if ((dollars < 0) || (cents < 0) || (rate < 0))
131 {
132 cout << "Illegal values for money or interest rate.\n";
133 exit(1);
134 }
```

The new definitions of get_balance and get_rate ensure that the output will still be in the correct units.

## DISPLAY 10.7 Alternative BankAccount Class Implementation (part 4 of 4)

```
129 dollars_part = dollars;
130 cents_part = cents;
131 interest_rate = fraction(rate);
132 }
133
134 void BankAccount::set(int dollars, double rate)
135 {
136 if ((dollars < 0) || (rate < 0))
137 {
138 cout << "Illegal values for money or interest rate.\n";
139 exit(1);
140 }
141 dollars_part = dollars;
142 interest_rate = fraction(rate);
143 }
```

Notice that there is an important difference between how you treat the public member functions and how you treat the private member functions. If you want to preserve the interface of an ADT class so that any programs that use it need not change (other than changing the definitions of the class and its member functions), then you must leave the public member function declarations unchanged. However, you are free to add, delete, or change any of the private member functions. In this example, we have added one additional private function called percent, which is the inverse of the function fraction. The function fraction converts a percentage to a fraction, and the function percent converts a fraction back to a percentage. For example, fraction(4.7) returns 0.047, and percent(0.047) returns 4.7.

### Changing private member functions

## Information Hiding

We discussed information hiding when we introduced functions in Chapter 3. We said that information hiding, as applied to functions, means that you should write your functions so that they could be used as black boxes, that is, so that the programmer who uses the function need not know any details about how the function is implemented. This principle means that all the programmer who uses a function needs to know is the function declaration and the accompanying comment that explains how to use the function. The use of private member variables and private member functions in the definition of an abstract data type is another way to implement information hiding, but now we apply the principle to data values as well as to functions.

## SELF-TEST EXERCISES

- 25. When you define an ADT as a C++ class, should you make the member variables public or private? Should you make the member functions public or private?

- 26. When you define an ADT as a C++ class, what items are considered part of the interface for the ADT? What items are considered part of the implementation for the ADT?

- 27. Suppose your friend defines an ADT as a C++ class in the way we described in Section 10.3. You are given the task of writing a program that uses this ADT. That is, you must write the main part of the program as well as any nonmember functions that are used in the main part of the program. The ADT is very long and you do not have a lot of time to write this program. What parts of the ADT do you need to read and what parts can you safely ignore?

- 28. Redo the three- and two-parameter constructors in Display 10.7 so that all member variables are set using a constructor initialization section.

## 10.4 INTRODUCTION TO INHERITANCE

One of the most powerful features of C++ is the use of *derived classes*. The word *inheritance* is just another name for the topic of derived classes. When we say that one class was derived from another class, we mean that the derived class was obtained from the other class by adding features. For example, suppose we defined a class for vehicles that has member variables to record the vehicle's number of wheels and maximum number of occupants. The class also has accessor and mutator functions. Imagine that we then define a class for automobiles that has member variables and functions just like the ones in the class of vehicles. In addition, our automobile class would have added member variables for such things as the amount of fuel in the fuel tank and the license plate number and would also have some added member functions. Instead of repeating the definitions of the member variables and functions of the class of vehicles within the class of automobiles, we could use C++'s inheritance mechanism and let the automobile class inherit all the member variables and functions of the class for vehicles.

Inheritance allows you to define a general class and then later define more specialized classes that add some new details to the existing general class. This saves work because the more specialized, or derived, class inherits all the properties of the general class and you, the programmer, need only program the new features. This section will first introduce the notion of inheritance and a derived class and then we briefly describe how to create your own derived
