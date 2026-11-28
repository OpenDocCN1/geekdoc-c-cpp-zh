When you are debugging a program with nested if/else statements, it’s important to know which if statement each else goes with. The rule for matching each else with the proper if is this: An else goes with the closest previous if statement that doesn’t already have its own else. This is easier to see when the statements are properly indented. Figure 4-8 shows lines similar to lines 21 through 37 of Program 4-11. It illustrates how each else should line up with the if it belongs to. These visual cues are important because nested if statements can be very long and complex.

# Figure 4-8

![](bbox=[0.142, 0.292, 0.852, 0.558])

# Checkpoint

+   4.21 If you execute the following code, what will it display if the user enters 5? 15? 30? -1?

```
int number;

cout << "Enter a number: ";
cin >> number;
if (number > 0)
{   cout << "Zero  ";
    if (number > 10)
    {   cout << "Ten  ";
        if (number > 20)
        {   cout << "Twenty  ";
        }
    }
}
```