
## Contents of Budget.h

```cpp
#include "Budget.h"
#include <iomanip>
using namespace std;

class Budget
{
private:
    static double corpBudget;

public:
    static void divBudget(double x)
    { corpBudget += x; }

    double getDivBudget() const
    { return divBudget; }

    static void mainOffice(double)
    { return corpBudget; }
};

#endif
```

## Contents of Budget.cpp

```cpp
#include "Budget.h"

// Definition of the static member of Budget class.
double Budget::corpBudget = 0;

///////////////////////////////////////////////////////////////
// Definition of static member function mainOffice.
// This function adds the main office's budget request to
// the corpBudget variable.
///////////////////////////////////////////////////////////////
void Budget::mainOffice(double budReq)
{
    corpBudget += budReq;
}
```

```cpp
/*
 * This program demonstrates a static class member function.
 */
#include <iostream>
#include <iomanip>
#include "Budget.h" // For Budget class declaration
using namespace std;

int main()
{
    const int NUM_DIVISIONS = 4;

    // Get the budget requests for each division.
    cout << "Enter the main office's budget request: ";
    double mainOfficeRequest;
    cin >> mainOfficeRequest;

    // Call the static member function of the Budget class.
    Budget::mainOffice(mainOfficeRequest);

    // Get the budget requests for each division.
    for (int count = 0; count < NUM_DIVISIONS; count++)
    {
        double budget;

        cout << "Enter the budget request for division "
             << (count + 1) << ": ";
        cin >> budget;
        Budget::addBudget(budget);
    }

    // Display the budget for each division.
    cout << "\nHere are the division budget requests:\n";
    cout << "----------------------------------------\n";
    for (int count = 0; count < NUM_DIVISIONS; count++)
    {
        cout << "Division " << count << ": $" << div->getBudget()
             << endl;
        count++;
    } // While total budget requests
    // remaining in main office's
    // budget.
    cout << "Budget requesting done!\n\n";
    return 0;
}
```

Program Output with Example Input Shown in Bold
Enter the main office's budget: 400000(Enter)
Enter the budget request for Division 1 100000(Enter)
Enter the budget request for Division 2 210000(Enter)
Enter the budget request for Division 3 120000(Enter)
Enter the budget request for Division 4 180000(Enter)
Here are the division budget requests:
Division 1 $ 102000.00
Division 2 $ 214200.00
Division 3 $ 122400.00
Division 4 $ 183600.00
Total Requests $ 619200.00

Notice the statement that calls the static function mainOffice().

Calls to static member functions are normally made by combining the function name with the class name and the scope resolution operator (::). However, static member functions have also been defined, by connecting their names to the object with the dot operator. Thus the last output statement of Program 11-3 could be written as

```cpp
cout << division[i].getBudget() << endl;
```

The this pointer cannot be used in a static member function, because static member functions are not called through any instance of their class. Moreover, a static member function cannot access an instance member of its class unless it specifies which instance of the member belongs to. For example, in the class

```cpp
class StatCounter
{
private:
    int num;
public:
    static int output()
    {
        return num; // Increment access of num-
    }
    static int num;
    StatCounter::StatCounter() { this->num = 0; }
}
```

The attempt to access x in the statement cout << x is incorrect because it is tantamount to an implicit use of the this pointer, which the static function output does not have. In contrast, in the following modified example of the same class, the static member function print correctly accesses the private member num because it is qualified with the name of a class object passed to it as a parameter.

```cpp
class StatCounter
{
private:
    int num;
public:
    static void print(StatCounter &)
    {
        cout << num;
    }
    StatCounter::StatCounter() { this->num = 0; }
}
```

An advantage of static member functions is they can be called before any instances of the class have been created. This allows them to be used to perform complex initialization tasks that have to be done before objects of the class have been created.

## 11.3 Friends of Classes

CONCEPT: A friend is a function that is not a member of a class, but has access to the private members of the class.

Private members are hidden from all parts of the program outside the class, and accessing them requires a call to a public member function. Sometimes you will want to create an exception to that rule. A friend function is a function that is not a member of a class, but that has access to the class's private members. In other words, a friend function is as if it were a member of the class. A friend function can be a regular stand-alone function, or it can be a member of another class. (In fact, an entire class can be declared a friend of another class.)

In order for a function or class to become a friend of another class, it must be declared as such by the class granting it access. Classes keep a "list" of their friends, and only the external functions or classes whose names appears in the list are granted access. A function is declared a friend by the keyword friend in the class's prototype of the function. Here is the general format:

```cpp
friend return_type function_name(parameter_type list);
```

In the following declaration of the Budget class, the addBudget function of another class, Aux, has been declared a friend:

```cpp
class Budget
{
private:
    static double corpBudget;
    void divideBudget();
public:
    Budget() { divBudget = 0; }
    void addBudget(double x)
    { divBudget += x;
      corpBudget += divBudget; }
    double getDivBudget() const
    { return divBudget; }
    static double getCorpBudget() { return corpBudget; }
    static void mainBudget(double x)
    { corpBudget = x; }
    friend void auxOffice::addBudget(double); // A friend
};
```

Let's assume another class Aux represents a division's auxiliary office, perhaps in another country. The auxiliary office makes a separate budget request, which must be added to the overall corporate budget. The friend declaration of the Acct::addbudget function tells the compiler that the function is to be granted access to Budget's private members. The function takes an argument of type double representing an amount to be added to the corporate budget:

```cpp
class Acct
{
private:
    double amt;
    // double addbudget;
public:
    Acct ( double amt = 0.0 )
    { budget::corpbudget += amt;
      addbudget( amt ); return amtbudget; }
};
```

And here is the definition of the Acct::addbudget member function:

```cpp
void Acct::addbudget( double b )
{
    amtbudget += b;
    budget::corpbudget += amtbudget;
}
```

The parameter b is added to the corporate budget, which is accessed by using the expression budget::corpbudget. Program 11-4 demonstrates the classes in a complete program.

Program 11-4

## Contents of auxil.h

```cpp
#include "AUXIL.H"
#define AUXIL_H
// Auxiliary AUXIL.H
// For Aux class declaration.
class Aux
{
    private:
        static double auxbudget;
    public:
        Aux() { auxbudget = 0.0; }
        static void addAuxBudget( double )
        { double auxBudget( ) { return auxbudget; }
        }
        double Aux::auxbudget;
#endif
```

## Contents of budget.h

```cpp
#include "BUDGET.H"
#define BUDGET_H
// Main BUDGET.H
// For Aux class declaration.
class Budget
{
    private:
        static double corpbudget;
    public:
        Budget() { corpbudget = 0.0; }
        static void addCorpBudget( double )
        { static double divbudget;
          void divbudget( double )
          { budget( ) { divbudget += divbudget; }
          void getDivBudget( ) { return divbudget; }
          static double getCorpBudget( ) { return corpbudget; }
          static void mainDivBudget( double );
          friend void Aux::addAuxBudget( double );
        };
        double Budget::corpbudget;
#endif
```
