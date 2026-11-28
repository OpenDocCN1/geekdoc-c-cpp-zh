18. Write assignment statements that perform the following operations with int variable i, double variables d1 and d2, and char variable c.

+   A) Subtract 8.5 from d2 and store the result in d1.
+   B) Divide d1 by 3.14 and store the result in d2.
+   C) Store the ASCII code for the character 'F' in c.
+   D) Add 1 to i and store the new value back in i.
+   E) Add d1 to the current value of d2 and store the result back in d2 as its new value.

19. Modify the following program segment so it prints two blank lines between each line of text.

```
cout << "Two mandolins like creatures in the";
cout << "dark";
cout << "Creating the agony of ecstasy.";
cout << "       - George Barker";
```

20. Rewrite the follow statement to use the newline escape character, instead of an endl, each time subsequent output is to be displayed on a new line.

```
cout << "L" << endl
     << "E" << endl
     << "A" << endl
     << "F" << endl;
```

# Algorithm Workbench

21. Create detailed pseudocode for a program that calculates how many days are left until Christmas, when given as an input how many weeks are left until Christmas. Use variables named weeks and days.

22. Create detailed pseudocode for a program that determines how many full 12-egg cartons of eggs a farmer can pack when given as an input the number of eggs he has collected on a given day. Use variables named eggs and cartons.

23. Create detailed pseudocode for a program that determines distance traveled when given inputs of speed and time. Use variables named speed, time, and distance.

24. Create detailed pseudocode for a program that determines miles per gallon a vehicle gets when given inputs of miles traveled and gallons of gas used. Use variables named miles, gallons, and milesPerGallon.

# Predict the Output

25. What will the following programs print on the screen?

```
A) #include <iostream>
using namespace std;
int main()
{
   int freeze = 32, boil = 212;
   freeze = 0;
   boil = 100;
   cout << freeze << endl << boil << endl;
   return 0;
}
```