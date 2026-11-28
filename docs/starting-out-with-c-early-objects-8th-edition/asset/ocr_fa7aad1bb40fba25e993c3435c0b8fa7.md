# Program 4-18 (continued)

> **Program Output with Example Input Shown in Bold**
> Enter a number greater than 0: 2[Enter]
> Now enter another number: 7[Enter]
> The second number you entered was 7
> Your first number was 2

Program 4-18 has two separate variables named number. One is defined on line 7 in the outer block. The other is defined on line 13 in the inner block. The cin and cout statements in the inner block (belonging to the if statement) can only work with the number variable defined in that block. As soon as the program leaves that block, the inner number goes out of scope, revealing the outer number variable again.

> **WARNING!** Although it's perfectly acceptable to define variables inside nested blocks, you should avoid giving them the same names as variables in the outer blocks. It's too easy to confuse one variable with another.

# Checkpoint

+   4.27 Write an if statement that prints the message “The number is valid.” if the variable speed is within the range 0 through 200.
+   
+   4.28 Write an if statement that prints the message “The number is not valid.” if the variable speed is outside the range 0 through 200.
+   
+   4.29 Find and fix the errors in the following program.

```
#include <iostream>
using namespace std;

int main()
{
   cout << "This program calculates the area of a "
      << "rectangle. Enter the length: ";
   cin >> length;
   cin >> width;
   int length, width, area;
   area = length * width;
   cout << "The area is " << area << endl;
   return 0;
}
```

# 4.10 More About Characters and Strings

**CONCEPT:** Relational operators can also be used to compare characters and string objects.

Earlier in this chapter you learned to use relational operators to compare numeric values. They can also be used to compare characters and string objects.