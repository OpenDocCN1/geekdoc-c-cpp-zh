Functions may also be called in a hierarchical, or layered, fashion. This is demonstrated by Program 6-4, which has three functions: main, deep, and deeper.

# Program 6-4

```
// This program has three functions: main, deep, and deeper.
#include <iostream>
using namespace std;

/*************************************************************
* deeper *
* This function displays a message. *
*************************************************************/
void deeper()
{
   cout << "I am now inside the function deeper.\n";
}

/*************************************************************
* deep *
* This function displays a message. *
*************************************************************/
void deep()
{
   cout << "I am now inside the function deep.\n";
   deeper(); // Call function deeper
   cout << "Now I am back in deep.\n";
}

/*************************************************************
* main *
*************************************************************/
int main()
{
   cout << "I am starting in function main.\n";
   deep(); // Call function deep
   cout << "Back in function main again.\n";
   return 0;
}
```

# Program Output

I am starting in function main.
I am now inside the function deep.
I am now inside the function deeper.
Now I am back in deep.
Back in function main again.

In Program 6-4, function main only calls the function deep. In turn, deep calls deeper. The paths taken by this program are shown in Figure 6-5.