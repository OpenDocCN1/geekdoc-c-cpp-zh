the ++ in front of the variable, the order of these two actions is reversed. The expression ++v first increments the value of the variable v and then returns this increased value of v. For example, consider the following code:

```
int number = 2;
int value_produced = 2 * (++number);
cout << value_produced << endl;
cout << number << endl;
```

This code is the same as the previous piece of code except that the ++ is before the variable, so this code produces the following output:

```
6
3
```

Notice that the two increment operators number++ and ++number have the same effect on a variable number: They both increase the value of number by 1. But the two expressions evaluate to different values. Remember, if the ++ is before the variable, then the incrementing is done before the value is returned; if the ++ is after the variable, then the incrementing is done after the value is returned.

The program in Display 3.10 uses the increment operator in a while loop to count the number of times the loop body is repeated. One of the main uses of the increment operator is to control the iteration of loops in ways similar to what is done in Display 3.10.

# DISPLAY 3.10 The Increment Operator as an Expression (part 1 of 2)

```
//Calorie-counting program.
#include <iostream>
using namespace std;
int main( )
{
   int number_of_items, count,
   calories_for_item, total_calories;
   cout << "How many items did you eat today? ";
   cin >> number_of_items;
   total_calories = 0;
   count = 1;
   cout << "Enter the number of calories in each of the\n"
        << "number_of_items << " items eaten:\n";
   while (count++ <= number_of_items)
```

(continued)