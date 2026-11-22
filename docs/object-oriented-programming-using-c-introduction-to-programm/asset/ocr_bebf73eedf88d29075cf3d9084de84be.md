![](bbox=[0.015, 0.11, 0.48, 0.225])

Figure 3-34 A sample execution of the program in Figure 3-33

# TWO TRUTHS AND A LIE: MAKING DECISIONS WITH STRUCTURE FIELDS

Consider the following Mortgage structure:

```
struct Mortgage
{
    int accountNum;
    double balance;
};
```

Assume you have made these declarations: Mortgage mort1, mort2;

+   1. The following is a valid Boolean expression: Mortgage.balance < 0
+   2. The following is a valid Boolean expression: mort1.balance == mort2.balance
+   3. The following is a valid Boolean expression: mort1.accountNum == 9999

The slide statement is if you use the name of the object, add a dot, and then the member name to make comparisons; you do not use the structure name

# YOU DO IT

# USING A SINGLE-ALTERNATIVE if

In the following steps, you create a program that demonstrates some of the decision-making capabilities of C++. You will write an interactive program that offers advice on what type of pet to select, based on the potential owner's time at home and availability and size of a yard.

+   1. Open your C++ editor and type identifying comment lines. Then type the following statements:

```
#include<iostream>
using namespace std;
```