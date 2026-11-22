# Program 3

```
1 // This program demonstrates a simple while loop.
2
3 #include <iostream>
4 using namespace std;
5
6 int main()
7 {
8 int number = 0;
9
10 while (number < 5)
11 {
12 cout << "Hello\n";
13 number++;
14 }
15 cout << "That's all!\n";
16 return 0;
17 }
```

# Program Output

```
Hello
Hello
Hello
Hello
Hello
That's all
```

Let's take a closer look at this program. In line 7 an integer variable, number, is defined and initialized with the value 0. In line 9 the while loop begins with this statement:

```
while (number < 5)
```

This statement tests the variable number to determine whether it is less than 5. If it is, then the statements in the body of the loop (lines 11 and 12) are executed:

```
cout << "Hello\n";
number++;
```

The statement in line 11 prints the word "Hello." The statement in line 12 uses the increment operator to add one to number. This is the last statement in the body of the loop, so after it executes, the loop starts over. It tests the expression number < 5 again, and if it is true, the statements in the body of the loop are executed again. This cycle repeats until the expression number < 5 is false. This is illustrated in Figure 2.

Each repetition of a loop is known as an iteration. This loop will perform five iterations because the variable number is initialized with the value 0, and it is incremented each time the body of the loop is executed. When the expression number < 5 is tested and found to be false, the loop will terminate and the program will resume execution at the statement that immediately follows the loop. Figure 3 shows the logic of this loop.