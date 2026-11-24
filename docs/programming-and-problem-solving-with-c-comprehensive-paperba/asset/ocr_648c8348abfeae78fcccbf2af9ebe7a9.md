# SOFTWARE ENGINEERING TIP Conceptual Versus Physical Hiding of a Function Implementation, continued

This code works fine for now, but later another programmer decides to improve GetTemp so that it checks for a valid temperature range (as it should):

```
void GetTemp(int& temp)
// This function prompts for and reads a temperature
// and checks to be sure it is between -50 and 130
{
    cout << "Enter the outside temperature (-50 through 130): ";
    cin >> temp;
    while (temp < -50 || temp > 130) // temp is invalid . . .
    {
        cout << "Temperature must be"
             << " -50 through 130." << endl;
        cout << "Enter the outside temperature: ";
        cin >> temp;
    }
}
```

Unfortunately, this improvement causes main to become stuck in an infinite loop because GetTemp won't let us enter the value –1000. If the original implementation of GetTemp had been physically hidden, we would not have relied on the knowledge that it does not perform error checking.

Later in the book, you will learn how to write multifile programs and hide implementations physically. In the meantime, conscientiously avoid writing code that depends on the internal workings of a function.

# Writing Assertions as Function Documentation

We have been talking informally about preconditions and postconditions. From now on, we include preconditions and postconditions as comments to document function interfaces. Here’s an example:

```
void PrintAverage(float sum
                  int count)
// Pre: sum has been assigned and count is greater than 0
// Post: The average has been output on one line
{
    cout << "Average is " << sum / float(count) << endl;
}
```