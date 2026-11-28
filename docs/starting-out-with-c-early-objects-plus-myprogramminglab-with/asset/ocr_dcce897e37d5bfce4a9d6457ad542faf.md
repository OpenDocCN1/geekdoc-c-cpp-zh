# Program 4-24 (continued)

```
13 // The following switch statement is missing its break statements!
14 switch (choice)
15 {
16 case 'A':cout << "You entered A.\n";
17 case 'B':cout << "You entered B.\n";
18 case 'C':cout << "You entered C.\n";
19 default :cout << "You did not enter A, B, or C!\n";
20 }
21 return 0;
22 }
```

# Program Output with Example Input Shown in Bold

```
Enter A, B, or C: A[Enter]
You entered A.
You entered B.
You entered C.
You did not enter A, B, or C!
```

# Program Output with Different Example Input Shown in Bold

```
Enter A, B, or C: C[Enter]
You entered C.
You did not enter A, B, or C!
```

Without the break statement, Program 4-24 “falls through” all of the statements below the one with the matching case expression. Sometimes this is what you want. Program 4-25 lists the features of three TV models a customer may choose from. Model 100 includes a 42” LCD flat screen. Model 200 includes 1080p high definition picture as well as a 42” LCD flat screen. Model 300 includes all of this as well as a built-in digital video recorder (DVR). The program uses a switch statement with carefully omitted breaks to print the features of the selected model.

# Program 4-25

```
1 // This program is carefully constructed to use the
2 // "fall through" feature of the switch statement.
3 #include <iostream>
4 using namespace std;
5
6 int main()
7 {
8 int modelNum;
9
10 // Display available models and get the user's choice
11 cout << "Our TVs come in three models: The 100, 200, and 300.\n";
12 cout << "Which do you want? ";
13 cin >> modelNum;
14
```