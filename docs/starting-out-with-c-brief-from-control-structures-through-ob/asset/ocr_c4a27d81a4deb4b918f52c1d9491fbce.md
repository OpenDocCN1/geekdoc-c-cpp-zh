# Program 4-30 (continued)

# Program Output with Example Input Shown in Bold

Our TVs come in three models:
The 100, 200, and 300. Which do you want? 200 [Enter]
That model has the following features:
Stereo sound.
Remote control.

# Program Output with Example Input Shown in Bold

Our TVs come in three models:
The 100, 200, and 300. Which do you want? 300 [Enter]
That model has the following features:
Picture-in-a-picture.
Stereo sound.
Remote control.

# Program Output with Example Input Shown in Bold

Our TVs come in three models:
The 100, 200, and 300. Which do you want? 500 [Enter]
That model has the following features:
You can only choose the 100, 200, or 300.

Another example of how useful this “fall through” capability can be is when you want the program to branch to the same set of statements for multiple case expressions. For instance, Program 4-31 asks the user to select a grade of pet food. The available choices are A, B, and C. The switch statement will recognize either upper or lowercase letters.

# Program 4-31

```
1 // The switch statement in this program uses the "fall through"
2 // feature to catch both uppercase and lowercase letters entered
3 // by the user.
4 #include <iostream>
5 using namespace std;
6
7 int main()
8 {
9 char feedGrade;
10
11 // Get the desired grade of feed.
12 cout << "Our pet food is available in three grades:\n";
13 cout << "A, B, and C. Which do you want pricing for? ";
14 cin >> feedGrade;
15
16 // Display the price.
17 switch(feedGrade)
18 {
19 case 'a':
20 case 'A': cout << "30 cents per pound.\n";
21 break;
```