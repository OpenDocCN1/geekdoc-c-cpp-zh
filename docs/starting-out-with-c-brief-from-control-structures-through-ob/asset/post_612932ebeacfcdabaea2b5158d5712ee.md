
## 5.6 The for Loop

**CONCEPT:** The for loop is ideal for performing a known number of iterations.

In general, there are two categories of loops: conditional loops and count-controlled loops. A *conditional loop* executes as long as a particular condition exists. For example, an input validation loop executes as long as the input value is invalid. When you write a conditional loop, you have no way of knowing the number of times it will iterate.

Sometimes you know the exact number of iterations that a loop must perform. A loop that repeats a specific number of times is known as a *count-controlled loop*. For example, if a loop asks the user to enter the sales amounts for each month in the year, it will iterate twelve times. In essence, the loop counts to twelve and asks the user to enter a sales amount each time it makes a count. A count-controlled loop must possess three elements:

- 1. It must initialize a counter variable to a starting value.
- 2. It must test the counter variable by comparing it to a maximum value. When the counter variable reaches its maximum value, the loop terminates.
- 3. It must update the counter variable during each iteration. This is usually done by incrementing the variable.

Count-controlled loops are so common that C++ provides a type of loop specifically for them. It is known as the *for loop*. The for loop is specifically designed to initialize, test, and update a counter variable. Here is the format of the for loop when it is used to repeat a single statement:

```
for (initialization; test; update)
 statement;
```

The format of the for loop when it is used to repeat a block is

```
for (initialization; test; update)
{
   statement;
   statement;
   // Place as many statements here
   // as necessary.
}
```

The first line of the *for* loop is the *loop header*. After the key word *for*, there are three expressions inside the parentheses, separated by semicolons. (Notice there is not a semicolon after the third expression.) The first expression is the *initialization expression*. It is normally used to initialize a counter variable to its starting value. This is the first action performed by the loop, and it is only done once. The second expression is the *test expression*. This is an expression that controls the execution of the loop. As long as this expression is true, the body of the *for* loop will repeat. The *for* loop is a pretest loop, so it evaluates the test expression before each iteration. The third expression is the *update* expression. It executes at the end of each iteration. Typically, this is a statement that increments the loop’s counter variable.

Here is an example of a simple for loop that prints "Hello" five times:

```
for (count = 1; count <= 5; count++)
cout << "Hello" << endl;
```

In this loop, the initialization expression is count = 1, the test expression is count <= 5, and the update expression is count++. The body of the loop has one statement, which is the cout statement. Figure 5-7 illustrates the sequence of events that takes place during the loop’s execution. Notice that Steps 2 through 4 are repeated as long as the test expression is true.

### Figure 5-7

![](img/8a6f7d0a364160fcfe3be8e8f9c9c10b_288_0.png)

Figure 5-8 shows the loop’s logic in the form of a flowchart.

### Figure 5-8

![](img/8a6f7d0a364160fcfe3be8e8f9c9c10b_288_1.png)

Notice how the counter variable, count, is used to control the number of times that the loop iterates. During the execution of the loop, this variable takes on the values 1 through 5, and when the test expression count <= 5 is false, the loop terminates. Also notice that in this example the count variable is used only in the loop header, to control the number of loop iterations. It is not used for any other purpose. It is also possible to use the counter variable within the body of the loop. For example, look at the following code:

```
for (number = 1; number <= 10; number++)
    cout << number << " " << endl;
```

The counter variable in this loop is number. In addition to controlling the number of iterations, it is also used in the body of the loop. This loop will produce the following output:

1 2 3 4 5 6 7 8 9 10

As you can see, the loop displays the contents of the number variable during each iteration. Program 5-9 shows another example of a for loop that uses its counter variable within the body of the loop. This is yet another program that displays a table showing the numbers 1 through 10 and their squares.

### Program 5-9

```
// This program displays the numbers 1 through 10 and
// their squares.
#include <iostream>
using namespace std;

int main()
{
   int num;

   cout << "Number Number Squared\n";
   cout << "------------------\n";
   for (num = 1; num <= 10; num++)
      cout << " " << "\t" << (num * num) << endl;
   return 0;
}
```

### Program Output

| Number | Number Squared |
|--------|----------------|
| 1 | 1 |
| 2 | 4 |
| 3 | 9 |
| 4 | 16 |
| 5 | 25 |
| 6 | 36 |
| 7 | 49 |
| 8 | 64 |
| 9 | 81 |
| 10 | 100 |

Figure 5-9 illustrates the sequence of events performed by this for loop, and Figure 5-10 shows the logic of the loop as a flowchart.

### Figure 5-9

Step 1: Perform the initialization expression.
Step 2: Evaluate the test expression. If it is true, go to Step 3. Otherwise, terminate the loop.
for (num = 1; num <= 10; num++)
cout << num << "\t" << (num * num) << endl;
Step 3: Execute the body of the loop.
Step 4: Perform the update expression, then go back to Step 2.

### Figure 5-10

![](img/8a6f7d0a364160fcfe3be8e8f9c9c10b_290_0.png)

### Using the for Loop Instead of while or do-while

You should use the for loop instead of the while or do-while loop in any situation that clearly requires an initialization, uses a false condition to stop the loop, and requires an update to occur at the end of each loop iteration. Program 5-9 is a perfect example. It requires that the num variable be initialized to 1, it stops the loop when the expression num <= 10 is false, and it increments num at the end of each loop iteration.

Recall that when we first introduced the idea of a counter variable we examined Program 5-6, which uses a while loop to display a table of numbers and their squares. Because the loop in that program requires an initialization, uses a false test expression to stop, and performs an increment at the end of each iteration, it can easily be converted to a for loop. Figure 5-11 shows how the while loop in Program 5-6 and the for loop in Program 5-9 each have initialization, test, and update expressions.

### Figure 5-11

```
Initialization expression

Test expression
int num = 1;
while (num <= 10)
{
cout << num << "\t\t" << (num * num) << endl;
num++;
}

Update expression
```

```
Initialization expression   Test expression   Update expression
for (num = 1; num <= 10; num++)
cout << num << "\t\t" << (num * num) << endl;
```

### The for Loop Is a Pretest Loop

Because the for loop tests its test expression before it performs an iteration, it is a pretest loop. It is possible to write a for loop in such a way that it will never iterate. Here is an example:

```
for (count = 11; count <= 10; count++)
cout << "Hello" << endl;
```

Because the variable count is initialized to a value that makes the test expression false from the beginning, this loop terminates as soon as it begins.

### Avoid Modifying the Counter Variable in the Body of the for Loop

Be careful not to place a statement that modifies the counter variable in the body of the for loop. All modifications of the counter variable should take place in the update expression, which is automatically executed at the end of each iteration. If a statement in the body of the loop also modifies the counter variable, the loop will probably not terminate when you expect it to. The following loop, for example, increments x twice for each iteration:

```
for (x = 1; x <= 10; x++)
{
cout << x << endl;
x++; // Wrong!
}
```

### Other Forms of the Update Expression

You are not limited to using increment statements in the update expression. Here is a loop that displays all the even numbers from 2 through 100 by adding 2 to its counter:

```cpp
for (num = 2; num <= 100; num += 2)
   cout << num << endl;
```

And here is a loop that counts backward from 10 down to 0:

```cpp
for (num = 10; num >= 0; num--)
   cout << num << endl;
```

### Defining a Variable in the for Loop's Initialization Expression

Not only may the counter variable be initialized in the initialization expression, it may be defined there as well. The following code shows an example. This is a modified version of the loop in Program 5-9.

```cpp
for (int num = 1; num <= 10; num++)
   cout << "count = " << num << endl;
```

In this loop, the num variable is both defined and initialized in the initialization expression. If the counter variable is used only in the loop, it makes sense to define it in the loop header. This makes the variable's purpose more clear.

When a variable is defined in the initialization expression of a for loop, the scope of the variable is limited to the loop. This means you cannot access the variable in statements outside the loop. For example, the following program segment will not compile because the last cout statement cannot access the variable count.

```cpp
for (int count = 1; count <= 10; count++)
   cout << count << endl;
cout << "count is now " << count << endl; // ERROR!
```

### Creating a User Controlled for Loop

Sometimes you want the user to determine the maximum value of the counter variable in a for loop, and therefore determine the number of times the loop iterates. For example, look at Program 5-10. It is a modification of Program 5-9. Instead of displaying the numbers 1 through 10 and their squares, this program allows the user to enter the maximum value to display.

### Program 5-10

```cpp
// This program demonstrates a user controlled for loop.
#include <iostream>
using namespace std;
int main()
{
   int num; // Loop counter variable
```
