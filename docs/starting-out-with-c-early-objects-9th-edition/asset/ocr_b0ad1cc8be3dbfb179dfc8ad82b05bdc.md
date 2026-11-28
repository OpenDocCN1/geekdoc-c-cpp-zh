+   9. infinite (or endless)

+   11. running total

+   13. sentinel

+   15. do-while

+   17. initialization, test, update

+   19. break

+   21. fstream

+   23. It will be erased and a new file with the same name will be created.

+   25. It marks the location of the next byte to be read. When an input file is opened, its read position is initially set to the first byte in the file.

```
int num;
cin >> num;
num *= 2;
while (num < 50)
{
    cout << num << endl;
    num *= 2;
}
```

```
for (int x = 0; x <= 1000; x += 10)
    cout << x;
```

```
for (int row = 1; row <= 3; row++)
{
    for (int star = 1; star <= 5; star++)
        cout << '* ';
    cout << endl;
}
```

```
char doAgain;
int sum = 0;

cout << "This code will increment sum 1 or more times.\n";
do
{
    sum++;
    cout << "Sum has been incremented. "
         << "Increment it again(y/n)? ";
    cin >> doAgain;
} while ((doAgain == 'y') || (doAgain == 'Y'));
cout << "Sum was incremented " << sum << " times.\n";
```

```
for (int count = 0; count < 50; count++)
    cout << "count is " << count << endl;
```

```
for (int num = 1; num <= 50; num++)
    outfile << num << " ";
```

+   39. Nothing will print. The erroneous semicolon after the while condition causes the while loop to end there. Because x will continue to remain 1, x < 10 will remain true and the infinite loop can never be exited.

+   41. 2 4 6 8 10