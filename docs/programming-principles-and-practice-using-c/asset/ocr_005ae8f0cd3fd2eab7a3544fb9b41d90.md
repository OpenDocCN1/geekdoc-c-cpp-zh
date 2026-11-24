Note first of all the call isalpha(ch). This call answers the question “Is ch a letter?”; isalpha() is part of the standard library that we get from std_lib_facilities.h. For more character classification functions, see §11.6. The logic for recognizing names is the same as that for recognizing numbers: find a first character of the right kind (here, a letter), then put it back using putback() and read in the whole name using >>.

Unfortunately, this doesn’t compile; we have no Token that can hold a string, so the compiler rejects Token(name,s). Fortunately, that’s easily fixed by adding that possibility to the definition of Token:

```
struct Token {
    char kind;
    double value;
    string name;
    Token(char ch):kind(ch), value(0) { }
    Token(char ch, double val):kind(ch), value(val) { }
    Token(char ch, string n):kind(ch), name(n) { }
};
```

We chose ‘l’ as the representation of the let token and the string let as our keyword. Obviously, it would be trivial to change that keyword to double, var, #, or whatever by changing the string deckey that we compare s to.

Now we try the program again. If you type this, you’ll see that it all works:

```
let x = 3.4;
let y = 2;
x + y * 2;
```

However, this doesn’t work:

```
let x = 3.4;
let y = 2;
x + y * 2;
```

What’s the difference between those two examples? Have a look to see what happens.

The problem is that we were sloppy with our definition of Name. We even “forgot” to define our Name production in the grammar (§7.8.2). What characters can be part of a name? Letters? Certainly. Digits? Certainly, as long as they are not the starting character. Underscores? Eh? The + character? Well? Eh? Look at the code again. After the initial letter we read into a string using >>. That accepts every character until it sees whitespace. So, for example, x+y*2; is a single name – even the trailing semicolon is read as part of the name. That’s unintended and unacceptable.