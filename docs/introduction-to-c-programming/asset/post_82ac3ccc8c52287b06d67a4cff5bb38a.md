
In this example, we'll get a series of values like:

```
1
0
-1
-2
-3
-4
```

and so on forever. This is because the condition of the while loop (count <= 20) will always be true because count keeps getting smaller each time through the loop.

There could also be a mistake in the loop conditional test as well, like:

```
int count;
// display odd numbers from 1 - 19
count = 1;
while (count != 20) {
    cout << count << endl;
    count = count + 2;
}
```

In this infinite loop example, the count loop counter variable will never exactly equal 20 — it'll be 17, then 19, then 21, and so forth, never equaling 20. This test will always be true, based on the changing values for count.

As we can see, infinite loops can occur in a variety of ways and are rarely useful in general programming; they should therefore be avoided. Always be aware of the components that manage your loops and make sure they don't create situations where the loop will execute forever.

## do-while Command

The second C looping command we will study is the do-while. It has a similar yet more specialized purpose than the while loop we just studied. The do-while is designed primarily to handle interactions with the user.

### do-while Command Syntax:

do statement while (expression);

### do-while Command Semantics:

"statement" will continue to execute as long as expression != 0 (true)."

statement will execute at least one time. For more than one statement inside the loop, use a block { } to surround the statements.

do-while loop commands are best-suited to handle interactions with the user (asking the user questions and expecting a specific type of response) because the do-while is guaranteed to execute at least one time, and whenever your program has to interact with the user, you want to ask the user your question at least once. Examples of do-while loop commands:

```
// Simple counting loop using do-while
count = 1;
do {
cout << count << endl;
count++;
} while (count <= 10);
```

```
// Asking the user to enter a value within a
// specified range of values (1 to 10)
do {
cout << "Enter a number from 1 to 10: ";
cin >> num;
if (num < 1 || num > 10)
cout << "Number is not in proper range!"
<< endl;
} while (num < 1 || num > 10);

cout << "You entered " << num << endl;
```

## do-while Loop Code Examples

dowhileEx1.cpp

```
// do-while Loop Example 1

#include <iostream>

int main () {
    int counter;

    cout << "do-while Loop Example 1"
         << endl << endl;

    counter = 1;
    do {
        cout << counter << endl;
        counter++;
    } while (counter <= 10);

    return 0;
}
```

This second example shows a classic approach to asking the user to enter a value within a specific range of values. Please pay close attention to the test used, as it requires a compound comparison to properly test for the range of values needed. Also note that the test is exactly the same for both the display of the “out of range” message, and the test to continue the loop.

doWhileEx2.cpp

```
// do-while Loop Example 2

#include <iostream>

int main() {
    int num;

    cout << "do-while Loop Example 2"
         << endl << endl;

    // asking the user to enter a value within a
    // specified range of values (1 to 10)
    do {
        cout << "Enter a number from 1 to 10: ";
        cin >> num;

        if (num < 1 || num > 10)
            cout << "Number is not in proper range!"
                 << endl;
    } while (num < 1 || num > 10);

    cout << endl << "You entered " << num << endl;

    return 0;
}
```

```
// do-while Loop Example 3
#include <iostream>
int main ( ) {
    int counter;
    double numEntered, sum;
    cout << "do-while Loop Example 3"
         << endl << endl;
    // asking the user to enter up to 10 values
    // or -1 to end the loop prematurely; find
    // the values' sum and average
    sum = 0.0;
    counter = 0;
    do {
        counter++;
        cout << "Enter a value: ";
        cin >> numEntered;
        sum = sum + numEntered;
    } while ( counter < 10 && numEntered != -1.0 );
    cout << "The sum is " << sum
         << " and the average is "
         << sum / counter << endl;
    return 0;
}
```

In the next do-while loop example, we are asking the user to enter one of three specific character values. Each of the values has to be individually tested, which complicates the test.

The first version of the loop uses the same technique that we used in the previous example, in that we test the value the user entered to see if an error message needs to be displayed, and we test the value to see if we can terminate the loop. This requires the complicated compound comparison to be stated twice. This can therefore lead to typing errors and syntax problems, especially if we needed to test a larger number of values (such as vowels).

The second version of the loop uses a different technique that makes it possible so you only have to specify the complex comparison once. It utilizes a technique called a flag – a separate variable that is set to 1 or 0 depending on whether the proper value has been entered.

This flag variable (named legal in this program), is initially set to 0, which assumes the user will not enter the proper value to terminate the loop; as you can see, this is what is tested in the while test of the loop. If the user enters one of the correct values, the else on the if will be executed, which will set the flag variable to 1, which will terminate the loop the next time the test is made.

dowhileEx4.cpp

```
// do-while Loop Example 4

#include <iostream>

int main () {
   char resp;
   int legal;

   cout << "do-while Loop Example 4"
        << endl << endl;

   // Get A, B, or C from the user
   do {
      cout << "Please enter either A, B or C: ";
      cin >> resp;
      if (resp != 'A' || resp != 'B' || resp != 'C')
         cout << "Invalid response, try again."
              << endl;
   } while (resp != 'A' || resp != 'B' || resp != 'C');

   cout << "Your valid entry was " << resp <<
        endl << endl;
}
```

```
// Get A, B, or C from the user using a
// different programming technique
// legal = 0; // assume response will be illegal
do {
   cout << "Please enter either A, B or C: ";
   cin >> resp;
   if (resp != 'A' && resp != 'B' && resp != 'C')
       cout << "Invalid response, try again."
           << endl;
   else legal = 1;
} while (legal == 0);
cout << "Your valid entry was " << resp <<
    endl << endl;
return 0;
}
```

In the following example program, we ask the user to enter an integer value in the range of 3 to 6. The program uses a standard do-while loop to accomplish this interaction.

After the user has entered a value in that range, a while loop is used to get the indicated number of double values from the user. During that process, it keeps track of the largest of the values the user enters.

Because this is accomplished with a loop, an easy algorithm can be used for determining the largest value. The algorithm basically says

- Assume the largest value is the first value entered. This can be done by checking the loop counter variable to see if it is equal to 1, which will happen only during the first time through the loop.
- If the value entered is not the first, compare the value against the previously determined largest value, and if the new value is larger, replace the value in the largest variable with the new value entered by the user.

This same approach can be used to keep track of the smallest value entered as well.

```
// do-while and while Loop Example 5
// Get 3-6 values from the user, and remember
// the largest of those values

#include <iostream>

int main () {
    int counter, numValues;
    double numEntered, largest;

    cout << "do-while & while Loop Example 5"
         << endl << endl;

    // get from the user a number in the range
    // of 3 to 6
    do {
        cout << "Enter value in range of 3 to 6: ";
        cin >> numValues;

        if (numValues < 3 || numValues > 6)
            cout << "Value out of range. Try again."
                 << endl;
    } while (numValues < 3 || numValues > 6);
    cout << endl;

    // get that number of values from the user,
    // remember the value of the largest of
    // the values entered
    counter = 1;
    while (counter <= numValues) {
        cout << "Enter value " << counter << ": ";
        cin >> numEntered;

        // assume the largest is the first value;
        if (counter == 1) largest = numEntered;
        // if not first value entered, compare largest
        // to the currently-entered user value
        else if (numEntered > largest)
            largest = numEntered;

        counter++;
    }

    cout << endl << "The largest value entered was "
         << largest << endl;
}
```
