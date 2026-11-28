
## Program 5-9 (continued)

## Program Output with Example Input Shown in Bold

Health Club Membership Menu

1. Standard Adult Membership
2. Child Membership
3. Senior Citizen Membership
4. Quit the Program

Enter your choice: 1[Enter]
For how many months? 4[Enter]
The total charges are $480.00

Health Club Membership Menu

1. Standard Adult Membership
2. Child Membership
3. Senior Citizen Membership
4. Quit the Program

Enter your choice: 4[Enter]

## Checkpoint

5.4 What will the following program segments display?

```
int count = 3;
do
    cout << "Hello World\n";
    count--;
while (count < 1);
```

```
int val = 5;
do
    cout << val << " ";
while (val >= 5);
```

```
int count = 0, number = 0, limit = 4;
do
{
    number += 2;
    count++;
} while(count < limit);
cout << number << " " << count << endl;
```

5.5 Write a program segment with a do-while loop that displays whether a user-entered integer is even or odd. The code should then ask the user if he or she wants to test another number. The loop should repeat so long as the user enters Y or y. Use a logical OR operator in the do-while loop test expression.

5.6 Revise your answer to question 5.5 to use the toupper function in the do-while loop test expression.

## 5.6 The for Loop

**CONCEPT:** The for loop is a pretest loop that combines the initialization, testing, and updating of a loop control variable in a single loop header.

![](img/9245f44394d422ccff065269d9e9978e_292_0.png)

In general, there are two categories of loops: conditional loops and count-controlled loops. A conditional loop executes as long as a particular condition exists. For example, an input validation loop executes as long as the input value is invalid. When you write a conditional loop, you have no way of knowing the number of times it will iterate.

Sometimes you know the exact number of iterations that a loop must perform. A loop that repeats a specific number of times is known as a count-controlled loop. For example, if a loop asks the user to enter the sales amounts for each month in the year, it will iterate twelve times. In essence, the loop counts to twelve and asks the user to enter a sales amount each time it makes a count. A count-controlled loop must possess three elements:

- 1. It must initialize a counter variable to a starting value.
- 2. It must test the counter variable by comparing it to a final value. When the counter variable reaches its final value, the loop terminates.
- 3. It must update the counter variable during each iteration. This is usually done by incrementing the variable.

Count-controlled loops are so common that C++ provides a type of loop specifically for them. It is known as the for loop. The for loop is specifically designed to initialize, test, and update a counter variable. Here is the format of the for loop.

```
for (initialization; test; update)
{
    statement;
    statement;
    // Place as many statements
    // here as necessary.
}
```

As with the other loops you have used, if there is only one statement in the loop body, the braces may be omitted.

The first line of the for loop is the loop header. After the keyword for, there are three expressions inside the parentheses, separated by semicolons. (Notice there is no semicolon after the third expression.) The first expression is the initialization expression. It is typically used to initialize a counter to its starting value. This is the first action performed by the loop and it is only done once.

The second expression is the test expression. It tests a condition in the same way the test expression in the while and do-while loop does, and controls the execution of the loop. As long as this condition is true, the body of the for loop will repeat. The for loop is a pretest loop, so it evaluates the test expression before each iteration.

The third expression is the update expression. It executes at the end of each iteration. Typically, this is a statement that increments the loop's counter variable.

Here is an example of a simple for loop that prints “Hello” five times:

```
for (count = 1; count <= 5; count++)
   cout << "Hello" << endl;
```

In this loop, the initialization expression is count = 1, the test expression is count <= 5, and the update expression is count++. The body of the loop has one statement, which is the cout statement. Figure 5-5 illustrates the sequence of events that take place during the loop’s execution. Notice that Steps 2 through 4 are repeated as long as the test expression is true.

### Figure 5-5

![](img/9245f44394d422ccff065269d9e9978e_293_0.png)

Figure 5-6 shows the loop’s logic in the form of a flowchart.

### Figure 5-6

![](img/9245f44394d422ccff065269d9e9978e_293_1.png)

Notice how the counter variable count is used to control the number of times the loop iterates. During the execution of the loop, this variable takes on the values 1 through 5, and when the test expression count <= 5 becomes false, the loop terminates. Also notice that in this example the count variable is used only in the loop header, to control the number of loop iterations. It is not used for any other purpose. However, it is also possible to use the counter variable within the body of a loop. For example, look at the following code:

```
for (number = 1; number <= 5; number++)
   cout << number << " ";
```

The counter variable in this loop is number. In addition to controlling the number of iterations, it is also used in the body of the loop. This loop will produce the following output:

1 2 3 4 5

As you can see, the loop displays the contents of the number variable during each iteration.

Program 5-10 is a new version of Program 5-6 that displays the numbers 1–5 and their squares by using a for loop instead of a while loop.

```
Program 5-10

1 // This program uses a for loop to display the numbers 1-5
2 // and their squares.
3 #include <iostream>
4 #include <iomanip>
5 using namespace std;
6
7 int main()
8 {
9    int num;
10
11   cout << "Number Square\n";
12   cout << "--------------\n";
13
14   for (num = 1; num <= 5; num++)
15      cout << setw(4) << num << setw(7) << (num * num) << endl;
16
17   return 0;
18 }
```

| Number | Square |
|--------|--------|
| 1 | 1 |
| 2 | 4 |
| 3 | 9 |
| 4 | 16 |
| 5 | 25 |

## The for Loop is a Pretest Loop

Because the for loop tests its test expression before it performs an iteration, it is possible to write a for loop in such a way that it will never iterate. Here is an example:

```
for (count = 11; count <= 10; count++)
    cout << "Hello" << endl;
```

Because the variable count is initialized to a value that makes the test expression false from the beginning, this loop terminates as soon as it begins.

## Avoid Modifying the Counter Variable in the Body of the for Loop

Although it is okay to use the counter variable inside the body of the loop, as we did in Program 5-10, be careful not to place a statement there that modifies it. All modifications of the counter variable should take place in the update expression, which is automatically executed at the end of each iteration. If a statement in the body of the loop also modifies the counter variable, the loop will probably not terminate when you expect it to. The following loop, for example, increments x twice for each iteration:

```
for (x = 1; x <= 10; x++)
{
    cout << x << endl;
    x++; // Wrong!
}
```

## Other Forms of the Update Expression

You are not limited to incrementing the loop control variable by just 1 in the update expression. Here is a loop that displays all the even numbers from 2 through 100 by adding 2 to its counter.

```
for (num = 2; num <= 100; num += 2)
    cout << num << endl;
```

And here is a loop that counts backward from 10 down to 0:

```
for (num = 10; num >= 0; num--)
    cout << num << endl;
```

## Defining a Variable in the for Loop's Initialization Expression

Not only may the counter variable be initialized in the initialization expression, it may be defined there as well. The following code shows an example. This is a modified version of the loop in Program 5-10.

```
for (int num = 1; num <= 5; num++)
    cout << setw(4) << num << setw(7) << (num * num) << endl;
```

In this loop, the num variable is both defined and initialized in the initialization expression. If the counter variable is used only in the loop, it is considered good programming practice to define it in the loop header. This makes the variable's purpose clearer.

However, when a variable is defined in the initialization expression of a for loop, the scope of the variable is limited to the loop. This means you cannot access the variable in statements outside the loop. For example, the following program segment will not compile because the last cout statement cannot access the variable count.

```
for (int count = 1; count <= 10; count++)
    cout << count << endl;

cout << "count is now " << count << endl; // ERROR!
