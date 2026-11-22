NOTE: The last character in endl is the lowercase letter L, not the number one.

Every time cout encounters an endl stream manipulator it advances the output to the beginning of the next line for subsequent printing. The manipulator can be inserted anywhere in the stream of characters sent to cout, outside the double quotes. The following statements show an example.

```
cout << "My pets are" << endl << "dog";
cout << endl << "cat" << endl << "bird" << endl;
```

Another way to cause cout to go to a new line is to insert an escape sequence in the string itself: An escape sequence starts with the backslash character (\) and is followed by one or more control characters. It allows you to control the way output is displayed by embedding commands within the string itself. Program 6 is an example.

# Program 6

```
// Yet another well-adjusted printing program
#include <iostream>
using namespace std;
int main()
{
   cout << "The following items were top sellers\n";
   cout << "during the month of June!\n";
   cout << "Computer games\nCoffee";
   cout << "\nAspirin\n";
   return 0;
}
```

# Program Output

The following items were top sellers
during the month of June:
Computer games.
Coffee
Aspirin

The newline escape sequence is \n. When cout encounters \n in a string, it doesn't print it on the screen, but interprets it as a special command to advance the output cursor to the next line. You have probably noticed inserting the escape sequence requires less typing than inserting endl. That's why many programmers prefer it.

A common mistake made by beginning C++-students is to use a forward slash (/) instead of a backslash (\) when trying to write an escape sequence. This will not work. For example, look at the following code.

```
// Error!
cout << "Four Score\nAnd seven/nYears ago.\n";
```