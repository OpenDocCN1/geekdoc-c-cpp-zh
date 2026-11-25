

```
cin >> first >> second; // read two strings
if (first == second) cout << "that's the same name twice\n";
if (first <= second)
    cout << first << " is alphabetically before " << second << "\n";
if (first > second)
    cout << first << " is alphabetically after " << second << "\n";
}
```

Here, we used an if-statement, which will be explained in detail in §4.4.1.1, to select actions based on conditions.

## 3.5 Assignment and initialization

In many ways, the most interesting operator is assignment, represented as =. It gives a variable a new value. For example:

```
int a = 3; // a starts out with the value 3
a: [ 3 ]
```

```
a = 4; // a gets the value 4 ("becomes 4")
a: [ 4 ]
```

```
int b = a; // b starts out with a copy of a's value (that is, 4)
a: [ 4 ]
b: [ 4 ]
```

```
b = a+5; // b gets the value a+5 (that is, 9)
a: [ 4 ]
b: [ 9 ]
```

```
a = a+7; // a gets the value a+7 (that is, 11)
a: [ 11 ]
b: [ 9 ]
```

That last assignment deserves notice. First, of all it clearly shows that = does not mean equals – clearly, a doesn't equal a+7. It means assignment, that is, to place a new value in a variable. What is done for a=a+7 is the following:

- 1. First, get the value of a; that's the integer 4.
- 2. Next, add 7 to that 4, yielding the integer 11.
- 3. Finally, put that 11 into a.

We can also illustrate assignments using strings:

```
string a = "alpha"; // a starts out with the value "alpha"
a: [ alpha ]

a = "beta"; // a gets the value "beta" (becomes "beta")
a: [ beta ]

string b = a; // b starts out with a copy of a's value (that is, "beta")
a: [ beta ]
b: [ beta ]

b = a+"gamma"; // b gets the value a+"gamma" (that is, "betagamma")
a: [ beta ]
b: [ betagamma ]

a = a+"delta"; // a gets the value a+"delta" (that is, "betadelta")
a: [ betadelta ]
b: [ betagamma ]
```

Above, we use “starts out with” and “gets” to distinguish two similar, but logically distinct, operations:

- - Initialization (giving a variable its initial value)
- - Assignment (giving a variable a new value)

These operations are so similar that C++ allows us to use the same notation (the =) for both:

```
int y = 8; // initialize y with 8
x = 9; // assign 9 to x

string t = "howdy!"; // initialize t with "howdy!"
s = "G'day"; // assign "G'day" to s
```

However, logically assignment and initialization are different. You can tell the two apart by the type specification (like int or string) that always starts an initialization; an assignment does not have that. In principle, an initialization always finds the variable empty. On the other hand, an assignment (in principle) must clear out the old value from the variable before putting in the new value. You can think of the variable as a kind of small box and the value as a concrete thing, such as a coin, that you put into it. Before initialization, the box is empty, but after initialization it always holds a coin so that to put a new coin in, you (i.e., the assignment operator) first have to remove the old one (“destroy the old value”). Things are not quite this literal in the computer’s memory, but it’s not a bad way of thinking of what’s going on.

### 3.5.1 An example: detect repeated words

Assignment is needed when we want to put a new value into an object. When you think of it, it is obvious that assignment is most useful when you do things many times. We need an assignment when we want to do something again with a different value. Let’s have a look at a little program that detects adjacent repeated words in a sequence of words. Such code is part of most grammar checkers:

```
int main()
{
    string previous = " "; // previous word; initialized to "not a word"
    string current; // current word
    while (cin>>current) // read a stream of words
        if (previous == current) // check if the word is the same as last
            cout << "repeated word: " << current << "\n";
        previous = current;
}
```

This program is not the most helpful since it doesn’t tell where the repeated word occurred in the text, but it’ll do for now. We will look at this program line by line starting with

```
string current; // current word
```

This is the string variable into which we immediately read the current (i.e., most recently read) word using

```
while (cin>>current)
```

This construct, called a while-statement, is interesting in its own right, and we’ll examine it further in §4.4.2.1. The while says that the statement after (cin>>current) is to be repeated as long as the input operation cin>>current succeeds, and cin>>current will succeed as long as there are characters to read on the standard input. Remember that for a string, >> reads whitespace-separated words. You terminate this loop by giving the program an end-of-input character (usually referred to as _end of file_). On a Windows machine, that's Ctrl+Z (Control and Z pressed together) followed by an Enter (return). On a Unix or Linux machine that's Ctrl+D (Control and D pressed together).

So, what we do is to read a word into current and then compare it to the previous word (stored in previous). If they are the same, we say so:

```
if (previous == current) // check if the word is the same as last
    cout << "repeated word: " << current << '\n';
```

Then we have to get ready to do this again for the next word. We do that by copying the current word into previous:

```
previous = current;
```

This handles all cases provided that we can get started. What should this code do for the first word where we have no previous word to compare? This problem is dealt with by the definition of previous:

```
string previous = " "; // previous word; initialized to "not a word"
```

The " " contains only a single character (the space character, the one we get by hitting the space bar on our keyboard). The input operator >> skips whitespace, so we couldn't possibly read that from input. Therefore, the first time through the while-statement, the test

```
if (previous == current)
```

fails (as we want it to).

One way of understanding program flow is to "play computer," that is, to follow the program line for line, doing what it specifies. Just draw boxes on a piece of paper and write their values into them. Change the values stored as specified by the program.

### TRY THIS

Execute this program yourself using a piece of paper. Use the input The cat cat jumped. Even experienced programmers use this technique to visualize the actions of small sections of code that somehow don't seem completely obvious.

### TRY THIS

Get the “repeated word detection program” to run. Test it with the sentence She she laughed He He He because what he did did not look very very good good. How many repeated words were there? Why? What is the definition of word used here? What is the definition of repeated word? (For example, is She she she a repetition?)

## 3.6 Composite assignment operators

Incrementing a variable (that is, adding 1 to it) is so common in programs that C++ provides a special syntax for it. For example:

```
++counter
```

means

```
counter = counter + 1
```

There are many other common ways of changing the value of a variable based on its current value. For example, we might like to add 7 to it, to subtract 9, or to multiply it by 2. Such operations are also supported directly by C++. For example:

```
a += 7; // means a = a+7
b -= 9; // means b = b-9
c *= 2; // means c = c*2
```

In general, for any binary operator oper, a oper= b means a = a oper b (§A.5). For starters, that rule gives us operators +=, -=, *=, /=, and %=. This provides a pleasantly compact notation that directly reflects our ideas. For example, in many application domains *= and /= are referred to as “scaling.”

### 3.6.1 An example: find repeated words

Consider the example of detecting repeated adjacent words above. We could improve that by giving an idea of where the repeated word was in the sequence. A simple variation of that idea simply counts the words and outputs the count for the repeated word:

```
int main()
{
```

