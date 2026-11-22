```
{
    cout << "You must earn at least $ " << MIN_INCOME
         << " to qualify.\n";
}
   return 0;
}
```

Notice the scope of years is only within the block where it is defined. The variable is not visible before its definition or after the closing brace of the block. This is true of any variable defined inside a set of braces.

**NOTE:** When a program is running and it enters the section of code that constitutes a variable’s scope, it is said that the variable *comes into scope*. This simply means the variable is now visible and the program may reference it. Likewise, when a variable *leaves scope*, it may no longer be used.

# Variables with the Same Name

When a block is nested inside another block, a variable defined in the inner block may have the same name as a variable defined in the outer block. As long as the variable in the inner block is visible, however, the variable in the outer block will be hidden. This is illustrated by Program 30.

# Program 30

```
// This program uses two variables with the name number.
#include <iostream>
using namespace std;

int main()
{
    // Define a variable named number.
    int number;

    cout << "Enter a number greater than 0: ";
    cin >> number;
    if (number > 0)
    {
        int number; // Another variable named number.
        cout << "Now enter another number: ";
        cin >> number;
        cout << "The second number you entered was "
             << number << endl;
    }
    cout << "Your first number was " << number << endl;
    return 0;
}
```

# Program Output with Example Input Shown In Bold

Enter a number greater than 0: 2 [Enter]
Now enter another number: 7 [Enter]
The second number you entered was 7
Your first number was 2