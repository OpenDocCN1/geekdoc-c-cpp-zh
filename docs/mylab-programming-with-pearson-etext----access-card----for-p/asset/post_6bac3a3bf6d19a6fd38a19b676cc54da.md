
and store the grade in a vector (covered in Chapter 8). Grades should be entered until the user enters -1 for a grade. The program should then scan through the vector and compute the histogram. In computing the histogram, the minimum value of a grade is 0 but your program should determine the maximum value entered by the user. Use a dynamic array to store the histogram. Output the histogram to the console. For example, if the input is:

- 20
- 30
- 4
- 20
- 30
- 20
- 30
- -1

Then the output should be:

- Number of 4's: 1
- Number of 20's: 2
- Number of 30's: 3

This page intentionally left blank

## Defining Classes

- 10.1 STRUCTURES 542
- Structures for Diverse Data 542
- Pitfall: Forgetting a Semicolon in a Structure Definition 547
- Structures as Function Arguments 548
- Programming Tip: Use Hierarchical Structures 549
- Initializing Structures 551
- 10.2 CLASSES 554
- Defining Classes and Member Functions 554
- Public and Private Members 559
- Programming Tip: Make All Member Variables Private 567
- Programming Tip: Define Accessor and Mutator Functions 567
- Programming Tip: Use the Assignment Operator with Objects 569

- Programming Example: BankAccount Class—Version 1 570
- Summary of Some Properties of Classes 574
- Constructors for Initialization 576
- Programming Tip: Always Include a Default Constructor 584
- Pitfall: Constructors with No Arguments Member Initializers and Constructor Delegation in C++11 587
- 10.3 ABSTRACT DATA TYPES 588
- Classes to Produce Abstract Data Types 589
- Programming Example: Alternative Implementation of a Class 593
- 10.4 INTRODUCTION TO INHERITANCE 598
- Derived Classes 599
- Defining Derived Classes 600

## INTRODUCTION

> "The time has come," the Walrus said,
> "To talk of many things:
> Of shoes—and ships—and sealing wax—
> Of cabbages—and kings—"
> LEWIS CARROLL, Through the Looking-Glass

In Chapter 6 you learned how to use classes and objects, but not how to define classes. In this chapter we will show you how to define your own classes. A class is a data type. You can use the classes you define in the same way you use the predefined data types, such as `int`, `char`, and `ifstream`. However, unless you define your classes the right way, they will not be as well behaved as the predefined data types. Thus, we spend a good deal of time explaining what makes for a good class definition and give you some techniques to help you define your classes in a way that is consistent with modern programming practices.

Before we introduce classes, we will first present structures (also known as `structs`). When used in the way we present them here, a structure is a kind of simplified class and structures will prove to be a stepping-stone to understanding classes.

## PREREQUISITES

This chapter uses material from Chapters 2 through 6.

## 10.1 STRUCTURES

As we said in Chapter 6, an object is a variable that has member functions, and a class is a data type whose variables are objects. Thus, the definition of a class should be a data definition that describes two things: (1) what kinds of values the variables can hold and (2) what the member functions are. We will approach class definitions in two steps. We will first tell you how to give a type definition for a `structure`. A structure (of the kind discussed here) can be thought of as an object without any member functions. After you learn about structures, it will be a natural extension to define classes.

### Structures for Diverse Data

Sometimes it is useful to have a collection of values of different types and to treat the collection as a single item. For example, consider a bank certificate of deposit, which is often called a CD. A CD is a bank account that does not allow withdrawals for a specified number of months. A CD naturally has three pieces of data associated with it: the account balance, the interest rate for the account, and the term, which is the number of months until maturity. The first two items can be represented as values of type double, and the number of months can be represented as a value of type int. Display 10.1 shows the definition of a structure called CDAccount that can be used for this kind of account. The definition is embedded in a complete program that demonstrates this structure type definition. As you can see from the sample dialogue, this particular bank specializes in short-term CDs, so the term will always be 12 or fewer months. Let’s look at how this sample structure is defined and used.

```
struct CDAccount
{
    double balance;
    double interest_rate;
    int term; //months until maturity
};
```

The keyword struct announces that this is a structure type definition. The identifier CDAccount is the name of the structure type. The name of a structure type is called the structure tag. The tag can be any legal identifier (but not a keyword). Although this convention is not required by the C++ language, structure tags are usually spelled with a mix of uppercase and lowercase letters, beginning with an uppercase letter. The identifiers declared inside the braces, { }, are called member names. As illustrated in this example, a structure type definition ends with both a brace, }, and a semicolon.

Where to place a structure definition

A structure definition is usually placed outside of any function definition (in the same way that globally defined constant declarations are placed outside of all function definitions). The structure type is then available to all the code that follows the structure definition.

Once a structure type definition has been given, the structure type can be used just like the predefined types int, char, and so forth. For example, the following will declare two variables, named my_account and your_account, both of type CDAccount:

```
CDAccount my_account, your_account;
```

A structure variable can hold values just like any other variable can hold values. A structure value is a collection of smaller values called member values. There is one member value for each member name declared in the structure definition. For example, a value of the type CDAccount is a collection of three member values: two of type double and one of type int. The member values that together make up the structure value are stored in member variables, which we discuss next.

Each structure type specifies a list of member names. In Display 10.1 the structure CDAccount has the three member names balance, interest_rate,

### DISPLAY 10.1 A Structure Definition (part 1 of 2)

```
//Program to demonstrate the CDAccount structure type.
#include <iostream>
using namespace std;
//Structure for a bank certificate of deposit:
struct CDAccount
{
    double balance;
    double interest_rate;
    int term; //months until maturity
};

void get_data(CDAccount& the_account);
/*Postcondition: the_account.balance and the_account.interest_rate
//have been given values that the user entered at the keyboard.

int main( )
{
    CDAccount account;
    get_data(account);

    double rate_fraction, interest;
    rate_fraction = account.interest_rate / 100.0;
    interest = account.balance * rate_fraction * (account.term / 12.0);
    account.balance = account.balance + interest;

    cout.setf(ios::fixed);
    cout.setf(ios::showpoint);
    cout.precision(2);
    cout << "When your CD matures in "
        << account.term << " months,\n"
        << "It will have a balance of $"
        << account.balance << endl;
    return 0;
}
//Uses iostream:
void get_data(CDAccount& the_account)
{
    cout << "Enter account balance: $";
    cin >> the_account.balance;
    cout << "Enter account interest rate: ";
    cin >> the_account.interest_rate;
    cout << "Enter the number of months until maturity\n"
        << "(must be 12 or fewer months): ";
    cin >> the_account.term;
}
}
```

### Sample Dialogue

```
Enter account balance: $100.00
Enter account interest rate: 10.0
Enter the number of months until maturity
(must be 12 or fewer months): 6
When your CD matures in 6 months,
it will have a balance of $105.00
```

and term. Each of these member names can be used to pick out one smaller variable that is a part of the larger structure variable. These smaller variables are called **member variables**. Member variables are specified by giving the name of the structure variable followed by a dot (that is, followed by a period) and then the member name. For example, if account is a structure variable of type CDAccount (as declared in Display 10.1), then the structure variable account has the following three member variables:

- account.balance
- account.interest_rate
- account.term

The first two member variables are of type **double**, and the last is of type **int**. These two variables can be used just like any other variables of those types. For example, the member variables above can be given values with the following three assignment statements:

```
account.balance = 1000.00;
account.interest_rate = 4.7;
account.term = 11;
```

The result of these three statements is diagrammed in Display 10.2. Member variables can be used in all the ways that ordinary variables can be used. For example, the following line from the program in Display 10.1 will add the value contained in the member variable account.balance and the value contained in the ordinary variable interest and will then place the result in the member variable account.balance:

```
account.balance = account.balance + interest;
```

Notice that you specify a member variable for a structure variable by using the dot operator in the same way you used it in Chapter 6, where the dot operator was used to specify a member function of a class. The only difference is that in the case of structures, the members are variables rather than functions.
