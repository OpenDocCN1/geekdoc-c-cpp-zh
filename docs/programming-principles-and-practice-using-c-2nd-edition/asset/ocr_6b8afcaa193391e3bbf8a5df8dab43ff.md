than a collection of if statements. However, this means that the case label values must be constants and distinct. For example:

```
int main() // case labels must be constants
{
    // define alternatives:
    int y = 'y'; // this is going to cause trouble
    constexpr char n = 'n';
    constexpr char m = 'm';
    cout << "Do you like fish?\n";
    char a;
    cin >> a;
    switch (a) {
    case n: // ...
        break;
    case y: // error: variable in case label
        ...
        break;
    case m:
        // ...
        break;
    case 'n': // error: duplicate case label (n's value is 'n')
        // ...
        break;
    default:
        ...
        break;
    }
}
```

Often you want the same action for a set of values in a switch. It would be tedious to repeat the action so you can label a single action by a set of case labels. For example:

```
int main() // you can label a statement with several case labels
{
    cout << "Please enter a digit\n";
    char a;
    cin >> a;
```