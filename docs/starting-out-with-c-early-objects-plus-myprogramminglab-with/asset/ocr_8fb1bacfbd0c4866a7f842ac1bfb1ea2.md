+   32. Write a nested loop that displays 10 rows of '#' characters. There should be 15 '#' characters in each row.

+   33. Rewrite the following code, converting the while loop to a do-while loop:

```
char doAgain = 'y';
int sum = 0;

cout << "This code will increment sum 1 or more times.\n";
while ((doAgain == 'y') || (doAgain == 'Y'))
{
    sum++;
    cout << "Sum has been incremented. Increment it again(y/n)? ";
    cin >> doAgain;
}
cout << "Sum was incremented " << sum << " times.\n";
```

+   34. Rewrite the following code, replacing the do-while loop with a while loop. When you do this you will no longer need an if statement.

```
int number;
cout << "Enter an even number: ";
do
{
    cin >> number;
    if (number % 2 != 0)
        cout << "\nNumber must be even. Reenter number: ";
} while (number % 2 != 0);
```

+   35. Convert the following while loop to a for loop:

```
int count = 0;
while (count < 50)
{
    cout << "count is " << count << endl;
    count++;
}
```

+   36. Convert the following for loop to a while loop:

```
for (int x = 50; x > 0; x--)
{
    cout << x << " seconds to go.\n";
}
```

+   37. Write a code segment that creates an ofstream object named outfile, opens a file named numbers.txt, and associates it with outfile. The code should then use a loop to write the numbers 1 through 100 to the file before closing it.

+   38. Write a code segment that creates an ifstream object named infile, opens the numbers.txt file created by the code in the previous question, and associates it with infile. The code should then use a loop to read and display all of the numbers in the file before closing it.