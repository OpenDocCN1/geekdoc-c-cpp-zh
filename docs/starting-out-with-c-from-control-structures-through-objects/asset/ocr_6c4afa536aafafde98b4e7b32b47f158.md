# Mixing cin >> and cin.get

Mixing cin >> with cin.get can cause an annoying and hard-to-find problem. For example, look at Program 3-22.

```
Program 3-22

// This program demonstrates a problem that occurs
// when you mix cin >> with cin.get().
#include <iostream>
using namespace std;

int main()
{
   char ch;
   int number;       // Define an integer variable

   cout << "Enter a number: ";
   cin >> number;    // Read an integer
   cout << "Enter a character: ";
   ch = cin.get();   // Read a character
   cout << "Thank You!\n";
   return 0;
}
```

```
Program Output with Example Input Shown in Bold
Enter a number: 100 [Enter]
Enter a character: Thank You!
```

When this program runs, line 12 lets the user enter a number, but it appears as though the statement in line 14 is skipped. This happens because cin >> and cin.get use slightly different techniques for reading data.

In the example run of the program, when line 12 executed, the user entered 100 and pressed the [Enter] key. Pressing the [Enter] key causes a newline character ( '\n' ) to be stored in the keyboard buffer, as shown in Figure 3-5. The cin >> statement in line 12 begins reading the data that the user entered, and stops reading when it comes to the newline character. This is shown in Figure 3-6. The newline character is not read, but remains in the keyboard buffer.

# Figure 3-5

![](bbox=[0.35, 0.78, 0.65, 0.88])