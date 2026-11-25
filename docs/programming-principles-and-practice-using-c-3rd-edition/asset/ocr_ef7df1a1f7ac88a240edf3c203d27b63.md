```
```cpp
else if (cin.fail()) { // we found something that wasn't an integer
    cin.clear(); // set the state back to good(); we want to look at the characters
    cout << "Sorry, that was not a number; please try again\n";
    for (char ch; cin>>ch && !isdigit(ch); ) // throw away non-digits
        ; // nothing ;
    if (!cin) // we didn't find a digit: give up
        error("no input:");
    cin.unget(ch); // put the digit back, so that we can read the number
}
else
    error("no input:"); // bad: give up
}
```
```

This is messy, and rather long-winded. In fact, it is so messy that we could not recommend that people write such code each time they needed an integer from a user. On the other hand, we do need to deal with the potential errors because people do make them, so what can we do? The reason that the code is messy is that code dealing with several different concerns is all mixed together:

+   - Reading values
+   - Prompting the user for input
+   - Writing error messages
+   - Skipping past "bad" input characters
+   - Testing the input against a range

The way to make code clearer is often to separate logically distinct concerns into separate functions. For example, we can separate out the code for recovering after seeing a "bad" (i.e., unexpected) character:

```
```cpp
void skip_to_int() {
    if (cin.fail()) { // we found something that wasn't an integer
        cin.clear(); // we'd like to look at the characters
        for (char ch; cin>>ch; ) { // throw away non-digits
            if (isdigit(ch) || ch=='-') {
                cin.unget(ch); // put the digit back, so that we can read the number
                return;
            }
        }
    }
    error("no input"); // eof or bad: give up
}
```
```

Given the skip_to_int() "utility function," we can write:

```
```cpp
int get10() {
    cout << "Please enter an integer in the range 1 to 10 (inclusive):\n";
    int n = 0;
```
```