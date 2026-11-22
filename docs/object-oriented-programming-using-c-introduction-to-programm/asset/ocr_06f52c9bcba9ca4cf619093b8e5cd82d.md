One way to accept multiple word names is to use the C++ getline() function. This function reads characters into an array up to a size limit, or until the newline character is encountered, whichever comes first. Figure 5-31 shows a sample program that uses getline() to store up to 10 characters in the name array. (See shaded statement.) The characters can include spaces, so, as you can see in Figure 5-32, a name containing a space is read in and stored correctly.

```
#include<iostream>
using namespace std;
int main()
{
    const int SIZE = 10;
    char name[SIZE];
    cout << "Enter a name ";
    cin.getline(name, SIZE);
    cout << "You entered " << name << endl;
    return 0;
}
```

# Figure 5-31 Program that uses the getline() function

38 You will learn about functions in Chapter 6. For now, you can use getline() without understanding how it works internally.

![](bbox=[0.2, 0.48, 0.57, 0.59])

# Figure 5-32 Sample execution of the program in Figure 5-31

# PITFALL: TRYING TO ASSIGN ONE STRING TO ANOTHER USING THE ASSIGNMENT OPERATOR

Another string-handling problem occurs when you attempt to assign one string to another. For example, suppose you have a string defined as char clubPresident[10] = "Eric"; and another string defined as char clubVicePresident[10] = "Danielle"; . If you want to assign the clubVicePresident name to the clubPresident name, you might suppose a statement like clubVicePresident = clubVicePresident ; would be appropriate. This statement attempts to use the assignment operator (equal sign) that you use when assigning values to simple data types. The problem is that clubPresident and clubVicePresident are not simple variables. They are arrays, and array names are addresses. The C++ compiler, not the programmer, decides where program components are located. You cannot change the address of an array, which is what you are attempting to do by assigning a value to clubPresident. An array name can never appear on the left side of an assignment operator; in other words, it is not an lvalue. An array name is a constant and cannot be changed using an assignment operator.