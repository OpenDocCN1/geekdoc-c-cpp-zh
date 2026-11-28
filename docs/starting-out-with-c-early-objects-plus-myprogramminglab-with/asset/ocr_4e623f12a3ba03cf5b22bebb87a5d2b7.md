```
B) // This code should average a set of numbers.
int numCount, total;
double average;

cout << "How many numbers do you want to average? ";
cin >> numCount;
for (int count = 0; count < numCount; count++)
{
    int num;
    cout << "Enter a number: ";
    cin >> num;
    total += num;
}
count++;
average = total / numCount;
cout << "The average is << average << endl;
```

```
45. A) // This code should display the sum of two numbers.
int choice, num1, num2;
do
{
    cout << "Enter a number: ";
    cin >> num1;
    cout << "Enter another number: ";
    cin >> num2;
    cout << "Their sum is " << (num1 + num2) << endl;
    cout << "Do you want to do this again?\n";
    cout << "1 = yes, 0 = no\n";
    cin >> choice;
} while (choice == 1)
```

```
B) // This code should display the sum of the numbers 1 - 100.
int count = 1, total;
while (count <= 100)
{
    total += count;
    cout << "The sum of the numbers 1 - 100 is ";
    cout << total << endl;
}
```

# Soft Skills

Programmers not only need to be able to analyze what is wrong with a faulty algorithm,
but also need to be able to explain the problem to others.

46. Write a clear problem description for a simple program and create a pseudocode
solution for it. The pseudocode should incorporate the logic, including all the
calculations, needed in the program, but should purposely contain a subtle logic error.
Then pair up with another student in the class who has done the same thinking and swap
your work. Each of you should trace the logic to find the error in the pseudocode you
are given, then clearly explain to your partner what the problem is, why the “code”
will not work as written, and what should be done to correct it.

As an alternative, your instructor may wish to provide you with a problem
description and an incorrect pseudocode solution. Again, the goal is not only for you
to find the error, but also to clearly explain what the problem is, why the “code” will
not work as written, and what should be done to correct it.