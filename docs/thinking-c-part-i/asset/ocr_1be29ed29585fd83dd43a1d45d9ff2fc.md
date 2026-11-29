```
Helloworld.cpp:6:11: warning: missing terminating '"' character
[--Winvalid-pp-token]
cout << "Hello World\n;
Helloworld.cpp:6:11: error: expected expression
Helloworld.cpp:10:2: error: expected '}'
}
Helloworld.cpp:5:1: note: to match this '{'
{
1 warning and 2 errors generated.
```

**NOTE:** When you are writing programs it is ALWAYS a good idea when writing paired punctuation symbols like the left and right parenthesis to write both characters of the pair of symbols. This can be a bit tricky as you may not know what you are going to place inside the pair of symbols. The point is that by beginning with the pair of symbols, you will never forget one of the pair. To take care of the problem of not knowing what may go into the symbols, simply leave some space between them when you write them so you have room for what will be written in them.

**Examples:**
(
)
[
]
{
}

| Symbol | Description |
| :--- | :--- |
| `'''` | The single apostrophe also always comes in pairs to denote the beginning of a special sequence and the end of a special sequence. This single apostrophe pair typically contains a single character except when the character is an 'escaped' character in which case the pair can contain two characters, the first of which is a backslash, and the second of which is a character. When, for example, wanting to display a quotation mark as a quotation character, it must be preceded by a backslash character, followed by the character '', followed by the closing single apostrophe. |
| `:` | The colon is used as a special purpose punctuation character. It appears in certain sentences to separate certain words from one |