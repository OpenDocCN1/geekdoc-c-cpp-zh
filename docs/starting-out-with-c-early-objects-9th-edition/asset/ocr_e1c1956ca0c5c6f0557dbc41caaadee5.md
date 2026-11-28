4.19 Write an if/else if statement that carries out the following logic. If the value of variable quantityOnHand is equal to 0, display the message “Out of stock”. If the value is greater than 0, but less than 10, display the message “Reorder”. If the value is 10 or more, do not display anything.

4.20 Write an if/else if statement that performs the same actions as in the above question when the value of quantityOnHand is equal to 0 or is greater than 0, but less than 10. However, when the value is 10 or more, it should display the message “Quantity OK”.

# 4.5 Menu-Driven Programs

CONCEPT: A menu is a set of choices presented to the user. A menu-driven program allows the user to determine the course of action by selecting it from the menu.

A menu is a screen displaying a set of choices the user selects from. For example, a program that keeps a mailing list might give you the following menu:

+   1. Add a name to the list.
+   2. Remove a name from the list.
+   3. Change a name in the list.
+   4. Print the list.
+   3. Quit the program.

The user selects one of the operations by entering its number. Entering 4, for example, causes the mailing list to be printed, and entering 5 causes the program to end. The if/else if structure can be used to set up such a menu. After the user enters a number, it compares the number to the available selections and executes the statements that perform the requested operation.

Program 4-10 calculates the charges for membership in a health club. The club has three membership packages to choose from: standard adult membership, child membership, and senior citizen membership. The program presents a menu that allows the user to choose the desired package and then calculates the cost of the membership.

# Program 4-10

```
1 // This menu-driven program uses an if/else statement to carry
2 // out the correct set of actions based on the user's menu choice.
3
4 #include <iostream>
5 #include <iomanip>
6 using namespace std;
7
8 int main()
9 {
10 // Constants for membership rates
11 const double ADULT_RATE = 120.0;
12 const double CHILD_RATE = 60.0;
13 const double SENIOR_RATE = 100.0;
```