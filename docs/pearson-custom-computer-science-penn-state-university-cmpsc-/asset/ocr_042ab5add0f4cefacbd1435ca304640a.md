```
case SENIOR_CHOICE:
   cout << "For how many months? ";
   cin >> months;
   charges = months * SENIOR;
   cout << "The total charges are $"
        << charges << endl;
   break;

case QUIT_CHOICE:
   cout << "Program ending.\n";
   break;

default:
   cout << "The valid choices are 1 through 4. Run the\n"
        << "program again and select one of those.\n";
}

}
```

# Program Output with Example Input Shown In Bold

Health Club Membership Menu

1. Standard Adult Membership
2. Child Membership
3. Senior Citizen Membership
4. Quit the Program

Enter your choice: 2 [Enter]
For how many months? 6 [Enter]
The total charges are $120.00

# Checkpoint

27 Explain why you cannot convert the following if/else if statement into a switch statement.

```
if (temp == 100)
   x = 0;
else if (population > 1000)
   x = 1;
else if (rate < .1)
   x = -1;
```

28 What is wrong with the following switch statement?

```
switch (temp)
{
   case temp < 0 : cout << "Temp is negative.\n";
                    break;
   case temp == 0: cout << "Temp is zero.\n";
                    break;
   case temp > 0 : cout << "Temp is positive.\n";
                    break;
}
```