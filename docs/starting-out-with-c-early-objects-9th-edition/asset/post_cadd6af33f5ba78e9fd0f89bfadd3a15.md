
```
```cpp
switch(workDay)
{
    case MONDAY : cout << "Monday";
                  break;
    case TUESDAY : cout << "Tuesday";
                   break;
    case WEDNESDAY: cout << "Wednesday";
                    break;
    case THURSDAY : cout << "Thursday";
                    break;
    case FRIDAY : cout << "Friday";
}
```
```

## Using Enumerators to Control a Loop

Because enumerators are stored in memory as integers, you can use them to control how many iterations a loop should perform. However, as discussed above, you cannot assign the result of a math operation to an enumerator without first casting the result to its enum data type. Therefore, you cannot use the ++ or -- operators directly on an enum variable. The following code will not work.

```
```cpp
double sales, total = 0.0;
for (Day workday = MONDAY; workday <= FRIDAY; workday++) // Wrong!
{
    cout << "Enter the sales for day " << (workday+1) << ": ";
    cin >> sales;
    total += sales;
}
```
```

We can solve the problem by changing the for statement to the following:

```
```cpp
for (Day workday = MONDAY; workday <= FRIDAY;
     workday = static_cast<Day>(workday + 1))
```
```

However, it is simpler to make the loop control variable an int. Then you can write the loop like this:

```
```cpp
for (int workday = MONDAY; workday <= FRIDAY; workday++)
{
    cout << "Enter the sales for day " << (workday+1) << ": ";
    cin >> sales;
    total += sales;
}
```
```

## Using Strongly Typed enums in C++ 11

C++ does not allow multiple enumerators with the same name within the same scope. That is, the same enumerator name cannot be a member of two different enumerated data types defined or used in the same scope. However, C++ 11 includes a new type of enum, known as a strongly typed enum (also known as an enum class), to get around this limitation. Here are two examples of a strongly typed enum declaration:

```
```cpp
enum class Presidents { MCKINLEY, ROOSEVELT, TAFT };
enum class VicePresidents { ROOSEVELT, FAIRBANKS, SHERMAN };
```
```

These statements declare two strongly typed enums, Presidents and VicePresidents. Notice that they look like regular enum declarations, except that the word class appears after enum. Although both enums contain the same enumerator, ROOSEVELT, these declarations will compile without an error.

When you use a strongly typed enumerated data type, however, you must prefix every enumerator you reference with the name of the enum it belongs to, followed by the :: operator. Here are three examples:

```
Presidents prez = Presidents::ROOSEVELT;
VicePresidents vp1 = VicePresidents::ROOSEVELT;
VicePresidents vp2 = VicePresidents::SHERMAN;
```

The first statement defines a Presidents variable named prez and initializes it with the Presidents::ROOSEVELT enumerator. The second statement defines a VicePresidents variable named vp1 and initializes it with the VicePresidents::ROOSEVELT enumerator. The third statement defines a VicePresidents variable named vp2 and initializes it with the VicePresidents::SHERMAN enumerator. Notice that even though the enumerator SHERMAN is only a member of one of the enumerated data types, it still must be preceded by the name of the enum it belongs to.

Here is an example of an if statement that compares the prez variable with an enumerator:

```
if (prez == Presidents::ROOSEVELT)
    cout << "Roosevelt is president!\n";
```

Strongly typed enumerators are stored as integers, like regular enumerators. However, if you want to retrieve a strongly typed enumerator's underlying integer value, you must use a cast operator. Here is an example that assigns the underlying integer value of the Presidents::ROOSEVELT enumerator to the variable x.

```
int x = static_cast<int>(Presidents::ROOSEVELT);
```

Here is another example. It displays the integer values of the Presidents::TAFT and the Presidents::MCKINLEY enumerators

```
cout << static_cast<int>(Presidents::ROOSEVELT) << " "
     << static_cast<int>(Presidents::TAFT) << endl;
```

When you declare a strongly typed enum, you can optionally specify any integer data type as the underlying type. You simply write a colon (:) after the enum name, followed by the desired data type. For example, the following statement declares an enum that uses the char data type for its enumerators:

```
enum class Day : char { MONDAY, TUESDAY, WEDNESDAY, THURSDAY, FRIDAY };
```

The following statement shows another example. This statement declares an enum named Water that uses unsigned as the data type of its enumerators. Additionally, values are assigned to the enumerators.

```
enum class Water : unsigned { FREEZING = 32, BOILING = 212 };
```

Program 7-16 illustrates the use of strongly typed enumerated data types.

## Program 7-16

```
// This program uses two strongly typed enumerated data types.
#include <iostream>
using namespace std;
enum class Presidents { MCKINLEY, ROOSEVELT, TAFT };
enum class VicePresidents { ROOSEVELT, FAIRBANKS, SHERMAN };
int main()
{
   Presidents prez = Presidents::ROOSEVELT;
   VicePresidents vp1 = VicePresidents::ROOSEVELT;
   VicePresidents vp2 = VicePresidents::SHERMAN;
   cout << static_cast<int>(prez) << " " << static_cast<int>(vp1)
        << " " << static_cast<int>(vp2) << endl;
   return 0;
}
```

## Program Output

1 0 2

## 7.14 Home Software Company OOP Case Study

You are a programmer for the Home Software Company assigned to develop a class that models the basic workings of a bank account. The class should perform the following tasks:

- Save the account balance.
- Save the number of transactions performed on the account.
- Allow deposits to be made to the account.
- Allow withdrawals to be taken from the account.
- Calculate interest for the period.
- Report the current account balance at any time.
- Report the current number of transactions at any time.

## Private Member Variables

Table 7-2 lists the private member variables needed by the class.

| Variable | Description |
| :--- | :--- |
| balance | A double that holds the current account balance |
| intRate | A double that holds the interest rate for the period |
| interest | A double that holds the interest earned for the current period |
| transactions | An integer that holds the current number of transactions |

## Public Member Functions

Table 7-3 lists the public member functions in the class.

| Function | Description |
| :--- | :--- |
| constructor | Takes arguments to be initially stored in the balance and intRate members. The default value for the balance is zero and the default value for the interest rate is 0.045. |
| makeDeposit | Takes a double argument that is the amount of the deposit. This argument is added to balance. |
| withdraw | Takes a double argument that is the amount of the withdrawal. This value is subtracted from the balance, unless the withdrawal amount is greater than the balance. If this happens, the function reports an error. |
| calcInterest | Takes no arguments. This function calculates the amount of interest for the current period, stores this value in the interest member, and then adds it to the balance member. |
| getBalance | Returns the current balance (stored in the balance member). |
| getInterest | Returns the interest earned for the current period (stored in the interest member). |
| getTransactions | Returns the number of transactions for the current period (stored in the transactions member). |

## The Class Declaration

The following listing shows the class declaration.

Contents of Account.h

```
1 // Account.h is the Account class specification file.
2 class Account
3 {
4 private:
5 double balance;
6 double intRate;
7 double interest;
8 int transactions;
9
10 public:
11 // Constructor
12 Account(double rate = 0.045, double bal = 0.0)
13 {
14 balance = bal; intRate = rate;
15 interest = 0.0; transactions = 0;
16 }
17
18 void makeDeposit(double amount)
19 {
20 balance += amount;
21 transactions++;
22 }
```
