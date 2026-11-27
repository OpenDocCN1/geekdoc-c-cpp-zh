Program 18-5 demonstrates the DynamicStack template. This program is a modification of Program 18-3. It creates a stack of strings, and then presents a menu that allows the user to push an item onto the stack, pop an item from the stack, or quit the program.

# Program 18-5

```
#include <iostream>
#include <string>
#include "DynamicStack.h"
using namespace std;
// Constants for the menu choices
const int PUSH_CHOICE = 1,
          POP_CHOICE = 2,
          QUIT_CHOICE = 3;
// Function prototypes
void menu(int &);
void getStackSize(int &);
void pushItem(DynamicStack<string> &);
void popItem(DynamicStack<string> &);
int main()
{
   int choice; // To hold a menu choice
   // Create the stack.
   DynamicStack<string> stack;
   do
   {
      // Get the user's menu choice.
      menu(choice);
      // Perform the user's choice.
      if (choice != QUIT_CHOICE)
      {
         switch (choice)
         {
            case PUSH_CHOICE:
               pushItem(stack);
               break;
            case POP_CHOICE:
               popItem(stack);
         }
      }
   } while (choice != QUIT_CHOICE);
   return 0;
}
/****************************************************************
 * The menu function displays the menu and gets                  *
 * the user's choice, which is assigned to the                   *
 * reference parameter.                                          *
***************************************************************/
```