Then the object account1 is initialized so that it represents an account with a balance of $100.00 and an interest rate of 2.3%.

On the other hand, if no arguments are given, as in the following example,

```
BankAccount account2;
```

then the object is initialized to represent an account with a balance of $0.00 and an interest rate of 0.0%. Notice that when the constructor has no arguments, you do not include any parentheses in the object declaration. The following is incorrect:

```
BankAccount account2(); //WRONG! DO NOT DO THIS!
```

In some cases, you can omit mutator member functions such as set once you have a good set of constructor definitions. You can use the overloaded constructor BankAccount in Display 10.6 to create a new BankAccount object with the values of your choice. However, invoking the constructor will create a new object, so if you want to change the existing member variables in the object, then you should use a mutator function.

# DISPLAY 10.6 Class with Constructors (part 1 of 3)

```
1 //Program to demonstrate the class BankAccount.
2
3 #include <iostream> This definition of BankAccount
4 using namespace std; is an improved version of the class
5 //Class for a bank account: BankAccount given in Display 10.5.
6 class BankAccount
7 {
8 public:
9 BankAccount(int dollars, int cents, double rate);
10 //Initializes the account balance to $dollars.cents and
11 //initializes the interest rate to rate percent.
12 BankAccount(int dollars, double rate);
13 //Initializes the account balance to $dollars.00 and
14 //initializes the interest rate to rate percent.
15 BankAccount( );
16 //Initializes the account balance to $0.00
17 //and the interest rate to 0.0%.
18 void set(int dollars, int cents, double rate);
19 //Postcondition: The account balance has been set to $dollars.cents;
20 //The interest rate has been set to rate percent.
21 void set(int dollars, double rate);
22 //Postcondition: The account balance has been set to $dollars.00.
23 //The interest rate has been set to rate percent.
24 void update( );
```