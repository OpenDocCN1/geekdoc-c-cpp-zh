```
```cpp
int main ( ) {
    int nr;
    string discard; // declare string object to handle discard
    int sum = 0, ct = 0;
    cout << " Enter your numbers, ending with control-z" << endl;
    while ( cin.eof() && cin.good()) {
        cin >> nr;
        if (!cin.eof()) {
            if (!cin.good()) { // if input data not valid
                cin.clear(); // clear the cin status bits
                cin >> discard; // and input invalid data
                // into discard string
                cout << " discard = " << discard << endl;
            }
            else {
                sum += nr;
                ct++;
                cout << " nr = " << nr << " sum = "
                << sum << " count = " << ct
                << endl;
            }
        }
    }
    if ( ct != 0 )
        cout << "average = " << (double) sum / ct << endl;
    system("PAUSE");
    return 0;
}
```
```

In this program, we see the declaration of string discard; Thereafter, in the while loop where the data is entered, we see that the data is entered into a variable named nr, which is declared to be of type int. This means, of course, that the program expects to see only valid integer input entered into that variable. When non-integer data is entered, the cin object sets the cin.good flag to indicate bad input data. However, the cin object does not advance the pointer to the input to pass over the bad data, which it expects the applications program to do. This program accomplishes the advance using the following steps.