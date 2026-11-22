# WRITING TYPICAL LOOPS

You use a loop any time you want to repeat actions. In addition to displaying a message multiple times, several programming situations commonly use loops. One situation where a loop is useful is in an interactive program, when you want to force the user to enter specific values so you are assured the values are valid before proceeding with the program. Another common situation is one where the user should enter hundreds or thousands of similar records for processing.

# A TYPICAL LOOP: INPUT VERIFICATION

Suppose a user must make a choice from a limited set of values. For example, if you ask a true/false question, you might require that a user respond with a “T” or an “F.” One way to handle this task would be to test the user’s response with an if statement, as in the program segment in Figure 4-5.

```
```cpp
cin >> userResponse;
if (userResponse == 'T')
    cout << "You responded True" << endl;
else
    cout << "You responded False" << endl;
```
```

> > **DON'T DO IT**
> > When the else clause executes, it might not be because the user responded False; it only means the user did not respond True.

Figure 4-5 Using an if-else that makes a possibly incorrect assumption

The limitation to the approach in Figure 4-5 is that any response other than “T” is assumed to be false. If the user enters a ‘t’, ‘R’, ‘X’, or any other character, the if statement displays “You responded False.” In some situations, this might be an acceptable outcome. However, perhaps the user did not intend the response to be “False”; maybe the user made a typographical error. To be more certain of the user’s intention, you can force the user to specifically enter a “T” or an “F” before proceeding.

One approach would be to use code like that in Figure 4-6. In this example, after the user enters a response, it is tested, and if it is not “T” or “F,” the user is prompted a second time and given another chance to enter an appropriate response. Then the program continues.

```
```cpp
cin >> userResponse;
if (userResponse != 'T' || userResponse != 'F')
{
    cout << "Invalid response. Please enter a T or an F" << endl;
    cin >> userResponse;
}
if (userResponse == 'T')
    cout << "You responded True" << endl;
else
    cout << "You responded False" << endl;
```
```

> > **DON'T DO IT**
> > When the else clause executes, it still does not mean the user responded False.

Figure 4-6 Reprompting a user after an invalid entry; still possibly making an incorrect assumption