Each of the data types in Table 2-6, except int, can be written in an abbreviated form by omitting the word int. Table 2-7 contrasts integer variable definitions using the full data type name with those using the shortened form. Because they simplify definition statements, programmers commonly use the abbreviated data type names.

# Table 2-7 Sample Integer Variable Definitions

| Definitions Using Full Data Type Names | Definitions Using Abbreviated Data Type Names |
|---|---|
| short int month; | short month; |
| unsigned short int amount; | unsigned short amount; |
| int days; | int days; // This has no short form |
| unsigned int speed; | unsigned speed; |
| long int deficit; | long deficit; |
| unsigned long int insects; | unsigned long insects; |
| long long int grandTotal; | long long grandTotal; |
| unsigned long long int population; | unsigned long long population; |

Program 2-9 uses integer, unsigned integer, and long integer variables.

# Program 2-9

```
1 // This program has variables of several of the integer types.
2 #include <iostream>
3 using namespace std;
4
5 int main()
6 {
7 int checking;
8 unsigned int miles;
9 long days;
10
11 checking = -20;
12 miles = 4276;
13 days = 192000;
14
15 cout << "We have made a long journey of " << miles << " miles.";
16 cout << "\nOur checking account balance is " << checking;
17 cout << "\nAbout " << days << " days ago Columbus ";
18 cout << "stood on this spot.\n";
19 return 0;
20 }
```

# Program Output

> We have made a long journey of 4276 miles.
> Our checking account balance is -20
> About 192000 days ago Columbus stood on this spot.

Notice in Program 2-9 that the variable days is assigned 192000 rather than 192,000 because C++ does not allow commas inside numeric literals.