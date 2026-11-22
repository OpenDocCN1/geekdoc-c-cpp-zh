
variable. For example, suppose you declare a double named someMoney and a reference named cash. When you write the following statements, someMoney and cash refer to the same variable:

```
double someMoney;
double &cash = someMoney;
```

After these statements, any change to cash modifies someMoney, and any change to someMoney alters cash. If you assign a value to either cash or someMoney, both hold the same value.

You can also declare a reference variable by inserting a space between the ampersand and the reference: double& doughy. This format makes sense if you think of dough as “type double reference” or “type double address.”

A reference variable is not the same as a pointer. A reference variable refers to the same memory address as does a variable, and a pointer holds the memory address of a variable. There are two major differences between reference variables and pointers:

- Pointers are more flexible.
- Reference variables are easier to use.

Pointers are more flexible because they can store the address of any variable of the correct type. You declare a pointer to a variable by placing an asterisk after the data type and in front of the pointer’s name. You assign a value to a pointer by inserting an ampersand in front of the name of the variable whose address you want to store in the pointer. If you declare an integer pointer named ptr and then declare three integers named x, y, and z, you can assign the address of any of the three integers to ptr. For example, each statement in Figure 6-25 is a legal statement.

You cannot always substitute reference variables for pointers. Pointers are more flexible. Pointers are easier to use. Chapter 5, you learned that you can perform arithmetic with pointers, referencing variables with pointers, and changing memory addresses.

```
int* ptr;
int x = 4, y = 12, z = 35;
ptr = &x;
cout << *ptr << endl; // output is 4
ptr = &y;
cout << *ptr << endl; // output is 12
ptr = &z;
cout << *ptr << endl; // output is 35
```

Figure 6-25 Using a pointer to hold different values

Figure 6-25 shows that when you want to use the value stored in the pointer (for example, to display it), you must use the asterisk to dereference the pointer, or use the value to which it points instead of the address it holds.

## PASSING VARIABLE ADDRESSES TO REFERENCE VARIABLES

Reference variables are easier to use than pointers because you don't need any extra punctuation to work with their values. You declare a reference variable by placing an ampersand in front of the variable's name. You assign a value to a reference variable by using another variable's name. The value in the reference is then accessed by using the variable's name. For example, Figure 6-26 shows statements that display reference variable values.

```
int x = 4, y = 12, z = 35;
int &ref = x;
cout << ref << endl; // output is 4
ref = y;
cout << ref << endl; // output is 12
ref = z;
cout << ref << endl; // output is 35
```

Figure 6-26 Using a reference

It can be easier to use a reference variable than a pointer when you want to pass the address of a variable to a function, thus allowing the function to alter the variable's memory location and to save the overhead incurred in making a copy. To work with the stored value in a reference variable, you don't need the asterisk notation.

> You must assign a value to a reference variable when you declare it. The following is illegal:
> int &badReference; // no assignment - illegal

Figure 6-27 shows a program that calls a getResults() function that serves the same purpose as the function in Figure 6-24. In this program, the getResults() function has been rewritten to accept two references for the dividend and modulus in place of the two pointers in the original version. Notice the following shaded differences between this version and the one in Figure 6-24:

- In the function prototype, ampersands are used in place of the asterisks.
- In the function call, the variable names are used without address operators.
- In the getResults() function header, ampersands are used in place of the asterisks.
- In the assignment statements within the getResults() function, no punctuation is necessary with the variables that hold the results.

```
#include<iostream>
using namespace std;
int main()
{
    int a = 19, b = 7, dividend, modulus;
    void getResults(int, int, int&, int&);
    getResults(a, b, dividend, modulus);
    cout << "Dividend is " << dividend << " and modulus is " <<
        modulus << endl;
    return 0;
}
void getResults(int num1, int num2, int oneAddress,
    int anotherAddress)
{
    oneAddress = num1 / num2;
    anotherAddress = num1 % num2;
}
```

Figure 6-27 Using reference variables in a function

When you pass a variable's address to a function, whether with a pointer or with a reference, any changes to the variable made by the function also alter the actual variable in the calling function, eliminating the need to return a value. In addition, the function no longer needs to make a copy of the variable. Passing an address is a double-edged sword, however. A function that receives an address may change the variable—but sometimes you might not want the variable changed. To pass an address (thus eliminating the copy of a variable) and still protect the variable from change, you may pass a reference as a constant.

> TIP Although you may pass a reference to a function as a constant (ensuring that the value will not be altered within the function), programmers do not frequently bother with this added modifier. In the C++ language, which preceded C#, the const modifier was used much more frequently. C# programmers tend to rely on the intelligence of the compiler. Not allowing a function to alter a parameter that should not be altered is aiding the principle of least privilege. This programming principle says you should give a process only the authority it needs to accomplish its job. You should adopt the style your supervisor or instructor prefers.

Figure 6-28 shows a complete program that prototypes and calls a function with a constant reference. The function, named computeDiscountedPrice(), computes a 20 percent discount on prices over $100, and a 10 percent discount on prices that are $100 or less. When the main() part of the program passes two arguments to the function, both are addresses, but the price variable is passed as a constant; it will not be altered by the function. Passing price's address eliminates the necessity of making a copy of the variable, but the function's price is unchangeable, eliminating possible errors. The address of priceAfterDiscount is not passed as a constant; its contents should and will be changed by the computeDiscountedPrice() function. Figure 6-29 shows a typical execution of the program.

```
#include<iostream>
using namespace std;
int main()
{
    double price, priceAfterDiscount;
    void computeDiscountedPrice(const double&, double&);
    cout << "Enter the price of the item ";
    cin >> price;
    computeDiscountedPrice(price, priceAfterDiscount);
    cout << "The original price is $ " << price << endl;
    cout << "Your final price after discount is $ " <<
    priceAfterDiscount << endl;
    return 0;
}
void computeDiscountedPrice(const double& itemPrice,
double result)
{
    const double CUT_OFF = 100.00;
    const double HIGH_DISCOUNT = 0.80;
    const double LOW_DISCOUNT = 0.90;
    if(itemPrice > CUT_OFF)
        result = itemPrice * HIGH_DISCOUNT;
    else
        result = itemPrice * LOW_DISCOUNT;
}
```

Figure 6-28 Using a constant reference as a function parameter

![](img/931ae0131a3043a96531f0f62c6ccd8c_280_0.png)

Figure 6-29 Typical execution of the program in Figure 6-28

> **Tip** The time and memory saved by passing a reference to a single variable a single time is minimal. However, if you apply the same techniques when passing many large objects that contain many fields, the time and memory savings are substantial.

In the program in Figure 6-28, if you removed the const modifier from both the declaration and header of computeDiscountedPrice(), you would not notice any difference in the
