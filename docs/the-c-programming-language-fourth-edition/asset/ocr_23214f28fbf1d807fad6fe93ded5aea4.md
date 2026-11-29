```
// write question
char answer = 0;
cin >> answer;
// read answer
ptg10564057
if (answer == 'y') return true;
return false;
}
```

To match the << output operator ("put to"), the >> operator ("get from") is used for input; cin is the standard input stream. The type of the right-hand operand of >> determines what input is accepted, and its right-hand operand is the target of the input operation. The \n character at the end of the output string represents a newline (§2.2.1).

The example could be improved by taking an n (for "no") answer into account: bool accept2()

```
{
cout << "Do you want to proceed (y or n)?\n";
// write question
char answer = 0;
cin >> answer;
// read answer
```