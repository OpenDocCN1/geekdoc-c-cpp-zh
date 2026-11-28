# Program 6-14 (continued)

```
/********************************************************************
 *
 * getChoice
 *
 * This function inputs, validates, and returns
 * the user's menu choice.
 ********************************************************************/
int getChoice()
{
   int choice;

   cin >> choice;
   while (choice < 1 || choice > 4)
   {
      cout << "The only valid choices are 1-4. Please re-enter. ";
      cin >> choice;
   }
   return choice;
}
/********************************************************************
 *
 * showFees
 *
 * This function uses the membership type, monthly rate, and
 * number of months passed to it as arguments to compute and
 * display a member's total charges. It then holds the screen
 * until the user presses the ENTER key. This is necessary
 * because after returning from this function the displayMenu
 * function will be called, and it will clear the screen.
 ********************************************************************/
void showFees(string memberType, double rate, int months)
{
   cout << endl
      << "Membership Type : " << memberType << " "
      << "Number of months: " << months << endl
      << "Total charges   : $" << (rate * months) << endl;

   // Hold the screen until the user presses the ENTER key.
   cout << "\nPress the Enter key to return to the menu. ";
   cin.get(); // Clear the previous \n out of the input buffer
   cin.get(); // Wait for the user to press ENTER
}
```

# Program Output with Example Input Shown in Bold

```
Health Club Membership Menu
1. Standard Adult Membership
2. Child Membership
3. Senior Citizen Membership
4. Quit the Program

1[Enter]
For how many months? 3[Enter]

Membership Type : Adult   Number of months: 3
Total charges   : $360.00

Press the Enter key to return to the menu.
```