```
!cin.eof() && cin.good())
intStack.push(num);
cout << "Reversed list of inputs: ";
while (!intStack.empty())
{
    cout << intStack.top() << " ";
    intStack.pop(); }
cout << endl;
return 0;
}
```

As the following output from the program run shows, this program reverses the order of the integers that are entered into it.

```
Enter an integer: 1
Enter an integer: 2
Enter an integer: 3
Enter an integer: ^Z
^Z
Reversed list of inputs 3 2 1
```

As you can see, this program allows the user to put a number of items on the stack, and then it retrieves and displays them one at a time until the stack is empty. The first while statement is the place where the items are entered onto the stack one at a time. Note that this while header contains a comma-separated list of expressions. The first two expressions prompt the user with a cout << statement and then use a cin >> statement to receive input into the program. These two statements have nothing to do with the condition to be tested. They are placed in these positions because it is convenient to do so and it is not against the syntax rules of C++. The actual condition to be tested is the expression !cin.eof()&&cin.good(). This condition appears last in the list of comma-separated expressions. Because it is last, it provides the conditional value to be tested.

The first two statements in this list do not contribute to the conditional value because any values that they may have produced are discarded at the points where their terminating