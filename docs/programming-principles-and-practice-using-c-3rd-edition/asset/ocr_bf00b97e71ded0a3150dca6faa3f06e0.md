discovered the hard way – throw an exception. So we need a new operation. The obvious place to put that is in Token_stream:

```
class Token_stream {
public:
    Token get();        // get a Token
    void putback(Token t);  // put a Token back
    void ignore(char c);    // discard characters up to and including a c
private:
    bool full = false;  // is there a Token in the buffer?
    Token buffer = 0;   // putback() saves its token here
};
```

This ignore() function needs to be a member of Token_stream because it needs to look at Token_stream’s buffer. We chose to make “the thing to look for” an argument to ignore() – after all, the Token_stream doesn’t have to know what the calculator considers a good character to use for error recovery. We decided that argument should be a character because we don’t want to risk composing Tokens – we saw what happened when we tried that. So we get

```
void Token_stream::ignore(char c)
// c represents the kind of Token
{
    if (full && c==buffer.kind) {    // first look in buffer
        full = false;
        return;
    }
    full = false;

    // now search input:
    char ch = 0;
    while (cin>>ch)
        if (ch==c) return;
}
```

This code first looks at the buffer. If there is a c there, we are finished after discarding that c; otherwise, we need to read characters from cin until we find a c.

We can now write clean_up_mess() rather simply:

```
void clean_up_mess()
{
    ts.ignore(print);
}
```

Dealing with errors is always tricky. It requires much experimentation and testing because it is extremely hard to imagine all the errors that can occur. Trying to make a program foolproof is always a very technical activity; amateurs typically don’t care. Quality error handling is one mark of a professional.