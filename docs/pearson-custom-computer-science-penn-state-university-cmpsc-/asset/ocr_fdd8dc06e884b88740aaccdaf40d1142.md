# Program 25 (continued)

```
15 // Display the model's features.
16 cout << "That model has the following features:\n";
17 switch (modelnum)
18 {
19 case 300: cout << "\tPicture-in-a-picture.\n";
20 case 200: cout << "\tStereo sound.\n";
21 case 100: cout << "\tRemote control.\n";
22 break;
23 default: cout << "You can only choose the 100,\n";
24 cout << "200, or 300.\n";
25 }
26 return 0;
27 }
```

# Program Output with Example Input Shown in Bold

Our TVs come in three models:
The 100, 200, and 300. Which do you want? 100 [Enter]
That model has the following features:
Remote control.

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

Another example of how useful this “fall through” capability can be is when you want the program to branch to the same set of statements for multiple case expressions. For instance, Program 26 asks the user to select a grade of pet food. The available choices are A, B, and C. The switch statement will recognize either upper or lowercase letters.

# Program 26

```
1 // The switch statement in this program uses the “fall through”
2 // feature to catch both uppercase and lowercase letters entered
3 // by the user.
4 #include <iostream>
```