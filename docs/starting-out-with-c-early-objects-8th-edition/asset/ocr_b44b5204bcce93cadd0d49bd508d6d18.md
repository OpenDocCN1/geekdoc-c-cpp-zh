```
cout << "This program finds the square of any integer.\n";
cout << "\nEnter an integer, or -99 to quit: ";
cin >> num;

while (num != -99)
{  cout << num << " squared is " << pow(num, 2.0) << endl;
   cout << "\nEnter an integer, or -99 to quit ";
   cin >> num;
}
```

# The do-while Loop

The do-while loop is a post test loop. It is ideal in situations where you always want the loop to iterate at least once. The do-while loop is a good choice for repeating a menu or for asking the user if they want to repeat a set of actions.

```
cout << "This program finds the square of any integer.\n";
do
{  cout << "\nEnter an integer: ";
   cin >> num;
   cout << num << " squared is " << pow(num, 2.0) << endl;
   cout << "Do you want to square another number? (Y/N) ";
   cin >> doAgain;
} while (doAgain == 'Y' || doAgain == 'y');
```

# The for Loop

The for loop is a pretest loop with built-in expressions for initializing, testing, and updating a counter variable. The for loop is ideal in situations where the exact number of iterations is known.

```
cout << "This program finds the squares of the integers "
     << "from 1 to 8.\n\n";
for (num = 1; num <= 8; num++)
{
   cout << num << " squared is " << pow(num, 2.0) << endl;
}
```

A program containing the above code for all three types of loops can be found in the loop-examples.cpp file on the book’s companion website, along with all the other programs in this chapter.

# 5.10 Nested Loops

CONCEPT: A loop that is inside another loop is called a nested loop.

In Chapter 4 you saw how one if statement could be nested inside another one. It is also possible to nest one loop inside another loop. The first loop is called the outer loop. The one nested inside it is called the inner loop. This is illustrated by the following two while loops. Notice how the inner loop must be completely contained within the outer one.

![](bbox=[0.07, 0.855, 0.16, 0.925])