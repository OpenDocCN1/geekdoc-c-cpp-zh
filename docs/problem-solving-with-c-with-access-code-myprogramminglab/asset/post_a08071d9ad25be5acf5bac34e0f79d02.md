
For example, if we are considering buying the “bad luck special,” which is a 13-inch pizza, then the radius is 6.5 inches. But the variable diameter is of type int. The constant 2 is also of type int. Thus, as we saw in Chapter 2, this line would perform integer division and would compute the radius 13/2 to be 6 instead of the correct value of 6.5, and we would have disregarded a half inch of pizza radius. In all likelihood, this would go unnoticed, but the result could be that millions of subscribers to the Pizza Consumers Union could be wasting their money by buying the wrong size pizza. This is not likely to produce a major worldwide recession, but the program would be failing to accomplish its goal of helping consumers find the best buy. In a more important program, the result of such a simple mistake could be disastrous.

How do we fix this mistake? We want the division by 2 to be regular division that includes any fractional part in the answer. That form of division requires that at least one of the arguments to the division operator / must be of type double. We can use type casting to convert the constant 2 to a value of type double. Recall that static_cast<double>(2), which is called a type casting, converts the int value 2 to a value of type double. Thus, if we replace 2 by static_cast<double>(2), that will change the second argument in the division from type int to type double, and the division will then produce the result we want. The rewritten assignment statement is

```
radius = diameter/static_cast<double>(2);
```

The complete corrected code for the function definition of unitPrice, along with the rest of the program, is shown in Display 4.10.

The type cast static_cast<double>(2) returns the value 2.0, so we could have used the constant 2.0 in place of static_cast<double>(2). Either way, the function unitPrice will return the same value. However, by using static_cast<double>(2), we make it conspicuously obvious that we want to do the version of division that includes the fractional part in an answer. If we instead used 2.0, then when revising or copying the code, we can easily make the mistake of changing 2.0 to 2, and that would produce a subtle problem.

We need to make one more remark about the coding of our program. As you can see in Display 4.10, when we coded tasks 4 and 5, we combined these two tasks into a single section of code consisting of a sequence of cout statements followed by an if-else statement. When two tasks are very simple and are closely related, it sometimes makes sense to combine them into a single task.

## Program Testing

Just because a program compiles and produces answers that look right does not mean the program is correct. In order to increase your confidence in your program, you should test it on some input values for which you know the correct answer by some other means, such as working out the answer with paper and pencil or by using a handheld calculator. For example, it does not make sense to buy a 2-inch pizza, but it can still be used as

### DISPLAY 4.10 Buying Pizza (part 1 of 2)

```
//Determines which of two pizza sizes is the best buy.
#include <iostream>
using namespace std;

double unitprice (int diameter, double price);
//Returns the price per square inch of a pizza. The formal
//parameter named diameter is the diameter of the pizza in inches.
//The formal parameter named price is the price of the pizza.

int main( )
{
 int diameter_small, diameter_large;
 double price_small, unitprice_small,
 price_large, unitprice_large;

 cout << "Welcome to the Pizza Consumers Union.\n";
 cout << "Enter diameter of a small pizza (in inches): ";
 cin >> diameter_small;
 cout << "Enter the price of a small pizza: $";
 cin >> price_small;
 cout << "Enter diameter of a large pizza (in inches): ";
 cin >> diameter_large;
 cout << "Enter the price of a large pizza: $";
 cin >> price_large;

 unitprice_small = unitprice(diameter_small, price_small);
 unitprice_large = unitprice(diameter_large, price_large);

 cout.setf(ios::fixed);
 cout.setf(ios::showpoint);
 cout.precision(2);
 cout << "Small pizza:\n"
 << "Diameter = " << diameter_small << " inches\n"
 << "Price = $" << price_small
 << " Per square inch = $" << unitprice_small << endl
 << "Large pizza:\n"
 << "Diameter = " << diameter_large << " inches\n"
 << "Price = $" << price_large
 << " Per square inch = $" << unitprice_large << endl;
 if (unitprice_large < unitprice_small)
 cout << "The large one is the better buy.\n";
 else
 cout << "The small one is the better buy.\n";

 cout << "Buon Appetito!\n";
 return 0;
```

### DISPLAY 4.10 Buying Pizza (part 2 of 2)

```
47 }
48
49 double unitprice(int diameter, double price)
50 {
51 const double PI = 3.14159;
52 double radius, area;
53
54 radius = diameter/static_cast<double>(2);
55 area = PI * radius * radius;
56 return (price/area);
57 }
58
```

### Sample Dialogue

Welcome to the Pizza Consumers Union.
Enter diameter of a small pizza (in inches): 10
Enter the price of a small pizza: $7.50
Enter diameter of a large pizza (in inches): 13
Enter the price of a large pizza: $14.75
Small pizza:
Diameter = 10 inches
Price = $7.50 Per square inch = $0.10
Large pizza:
Diameter = 13 inches
Price = $14.75 Per square inch = $0.11
The small one is the better buy.
Buon Appetito!

an easy test case for this program. It is an easy test case because it is easy to compute the answer by hand. Let's calculate the cost per square inch of a 2-inch pizza that sells for $3.14. Since the diameter is 2 inches, the radius is 1 inch. The area of a pizza with radius 1 is 3.14159 * 1^2, which is 3.14159. If we divide this into the price of $3.14, we find that the price per square inch is 3.14/3.14159, which is approximately $1.00. Of course, this is an absurd size for a pizza and an absurd price for such a small pizza, but it is easy to determine the value that the function unitprice should return for these arguments.

Having checked your program on this one case, you can have more confidence in it, but you still cannot be certain your program is correct. An incorrect program can sometimes give the correct answer, even though it will give incorrect answers on some other inputs. You may have tested an incorrect program on one of the cases for which the program happens to give the correct output. For example, suppose we had not caught the mistake we discovered when coding the function unitprice. Suppose we mistakenly used 2 instead of static_cast<double>(2) in the following line:

```
radius = diameter/static_cast<double>(2);
```

So that line reads as follows:

```
radius = diameter/2;
```

As long as the pizza diameter is an even number, like 2, 8, 10, or 12, the program gives the same answer whether we divide by 2 or by static_cast<double>(2). It is unlikely that it would occur to you to be sure to check both even- and odd-size pizzas. However, if you test your program on several different pizza sizes, then there is a better chance that your test cases will contain samples of the relevant kinds of data.

### PROGRAMMING TIP Use Pseudocode

Algorithms are typically expressed in pseudocode. Pseudocode is a mixture of C++ (or whatever programming language you are using) and ordinary English (or whatever human language you are using). Pseudocode allows you to state your algorithm precisely without having to worry about all the details of C++ syntax. When the C++ code for a step in your algorithm is obvious, there is little point in stating it in English. When a step is difficult to express in C++, the algorithm will be clearer if the step is expressed in English. You can see an example of pseudocode in the previous case study, where we expressed our algorithm for the function unitprice in pseudocode.

## SELF-TEST EXERCISES

- 15. What is the purpose of the comment that accompanies a function declaration?
- 16. What is the principle of procedural abstraction as applied to function definitions?
- 17. What does it mean when we say the programmer who uses a function should be able to treat the function like a black box? (Hint: This question is very closely related to the previous question.)
- 18. Carefully describe the process of program testing.
