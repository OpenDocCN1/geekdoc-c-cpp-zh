```
char cont; // Short for continue;
// continue is a key word and can't be used

do {
    cout << "Go Cadets!\n";
    cout << "Do you want to continue? Type Y for yes: \t";
    cin >> cont;
} while (cont == 'Y');
```

# 12.4 Event-Based Loops vs Count-Based Loops

Loops can be organized into two categories based on how you use them. These two categories are defined by if you want to do a certain number of iterations of the loop (a count-controlled loop) or continue until some event occurs, such a particular user input (an event-controlled loop). Let's look at code examples to differentiate the two. The first example shows an event-controlled while loop.

```
// Declares sum and temp. Initializes sum to 0.
int sum=0, temp;

cout << "Please give a number to add: ";
// User inputs into a temporary variable to add to sum
cin >> temp;

while (temp != 0)
{ // Sets sum equal to sum+temp at start of loop
    sum += temp;
    cout << "end = " << sum << endl;
    //asks user to input temp variable again
    cout << "Add another number? If yes, input "
    << "a nonzero integer. If no, input 0." << endl;
    cin >> temp;
}
```

This example shows a count-controlled while loop:

```
int counter = 1;

while(counter != 12)
{
    cout << counter << endl;
    counter++;
}
```