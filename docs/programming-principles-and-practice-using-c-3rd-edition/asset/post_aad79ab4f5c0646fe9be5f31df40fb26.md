
```
2
3
=2
2+2
=3
```

Hmm. Maybe our introduction of putback() and its use in expression() and term() didn't fix the problem. Let's try another test:

```
2 3 4+2*3-3
=2
=3
=4
=5
```

Yes! These are correct answers! But the last answer (6) is missing. We still have a token-look-ahead problem. However, this time the problem is not that our code “eats” characters, but that it doesn’t get any output for an expression until we enter the following expression. The result of an expression isn’t printed immediately; the output is postponed until the program has seen the first token of the next expression. Unfortunately, the program doesn’t see that token until we hit Return after the next expression. The problem isn’t really wrong; it is just a bit slow responding.

How can we fix this? One obvious solution is to require a “print command.” So, let’s accept a semicolon after an expression to terminate it and trigger output. And while we are at it, let’s add an “exit command” to allow for graceful exit. The character q (for “quit”) would do nicely for an exit command. In main(), we have

```
while (cin) {
    cout << "= " << expression() << '\n'; // version 2: '=' added
}
```

We can change that to the messier but more useful

```
double val = 0; // version 3: 'q' and ';' added
while (cin) {
    Token t = ts.get();
    if (t.kind == 'q') // 'q' for 'quit'
        break;
    if (t.kind == ';') // ';' for 'print now'
        cout << "= " << val << '\n';
    else {
        ts.putback(t);
        val = expression();
    }
}
```

Now the calculator is actually usable. For example, we get

```
2;
=2
2+3;
=5
3+4*5;
=23
q
```

At this point we have a good initial version of the calculator. It's not quite what we said we wanted, but we have a program that we can use as the base for making a more acceptable version. Importantly, we can now correct problems and add features one by one while maintaining a working program as we go along.

## 5.8 Token streams

Before further improving our calculator, let us show the implementation of Token_stream. After all, nothing – nothing at all – works until we get correct input. We implemented Token_stream first of all but didn't want too much of a digression from the problems of calculation before we had shown a minimal solution.

Input for our calculator is a sequence of tokens, just as we showed for (1.5.4)+11 above (§5.3.3). What we need is something that reads characters from the standard input, cin, and presents the program with the next token when it asks for it. In addition, we saw that we – that is, our calculator program – often read a token too many, so that we must be able to put it back for later use. This is typical and fundamental; when you see 1.5+4 reading strictly left to right, how could you know that the number 1.5 had been completely read without reading the +? Until we see the + we might be on our way to reading 1.55555. So, we need a “stream” that produces a token when we ask for one using get() and where we can put a token back into the stream using putback(). Everything we use in C++ has a type, so we have to start by defining the type Token_stream.

You probably noticed the public: in the definition of Token in §5.3.3. There, it had no apparent purpose. For Token_stream, we need it and must explain its function. A C++ user-defined type often consists of two parts: the public interface (labeled public:) and the implementation details (labeled private:). The idea is to separate what a user of a type needs for convenient use from the details that we need in order to implement the type, but that we'd rather not have users mess with:

```
class Token_stream {
public:
    // user interface
private:
    // implementation details
    // (not directly accessible to users of Token_stream)
};
```

Obviously, users and implementers are often just us “playing different roles,” but making the distinction between (the public) interface meant for users and the (private) implementation details used only by the implementer is a powerful tool for structuring code. The public interface should contain (only) what a user needs, which is typically a set of functions. The private implementation contains what is necessary to implement those public functions, typically data and functions dealing with messy details that the users need not know about and shouldn't directly use.

Let's elaborate the Token_stream type a bit. What does a user want from it? Obviously, we want get() and putback() functions – that's why we invented the notion of a token stream. The Token_stream is to make Tokens out of characters that it reads from input, so we need to define a Token_stream that reads from cin. Thus, the simplest Token_stream looks like this:

```
class Token_stream {
public:
    Token get();    // get a Token
    void putback(Token t);    // put a Token back
private:
    // ... implementation details ...
};
```

That's all a user needs to use a Token_stream. Experienced programmers will wonder why cin is the only possible source of characters, but we decided to take our input from the keyboard. We'll revisit that decision in a Chapter 6 exercise.

Why do we use the “verbose” name putback() rather than the logically sufficient put()? We wanted to emphasize the asymmetry between get() and putback(); this is an input stream, not something that you can also use for general output. Also, istream has a putback() function: consistency in naming is a useful property of a system. It helps people remember and helps people avoid errors.

We can now make a Token_stream and use it:

```
Token_stream ts;    // a Token_stream called ts
Token t = ts.get();    // get next Token from ts
// ...
ts.putback(t);    // put the Token back into ts
```

That's all we need to write the rest of the calculator.

### 5.8.1 Implementing Token_stream

Now, we need to implement those two Token_stream functions. How do we represent a Token_stream? That is, what data do we need to store in a Token_stream for it to do its job? We need space for any token we put back into the Token_stream. To simplify, let's say we can put back at most one token at a time. That happens to be sufficient for our program (and for many, many similar programs). That way, we just need space for one Token and an indicator of whether that space is full or empty:

```
class Token_stream {
public:
    Token get();    // get a Token (get() is defined in §5.8.2)
    void putback(Token t);    // put a Token back
private:
    bool full = false;    // is there a Token in the buffer?
    Token buffer;    // putback() saves its token here
};
```

Note the way we can initialize a data member inside the class itself. That's called default member initialization or in-class initialization (§8.4.2).

Now, we can define the two member functions. The putback() is easy, so we will define it first. The putback() member function puts its argument back into the Token_stream's buffer:

```
void Token_stream::putback(Token t)
{
    buffer = t;    // copy t to buffer
    full = true;   // buffer is now full
}
```

The keyword void (meaning “nothing”) is used to indicate that putback() doesn't return a value.

When we define a member of a class outside the class definition itself, we have to mention which class we mean the member to be a member of. We use the notation class_name::member_name for that. In this case, we define Token_stream's member putback.

Why would we define Token outside its class? The main answer is clarity: the class definition (primarily) states what the class can do. Member function definitions are implementations that specify how things are done. We prefer to put them “elsewhere” where they don't distract. Our ideal is to have every logical entity in a program fit on a screen. Class definitions typically do that if the member function definitions are placed elsewhere, but not if they are placed within the class definition (“in-class”).

If we wanted to make sure that we didn't try to use putback() twice without reading what we put back in between (using get()), we could add a test:

```
void Token_stream::putback(Token t)
{
    if (full) error("putback() into a full buffer");
    buffer = t;    // copy t to buffer
    full = true;   // buffer is now full
}
```

The test of full checks the precondition (§4.7.3.1) “Is the buffer already full?”

Obviously, a Token_stream should start out empty. That is, full should be false until after the first call of get(). We achieve that by initializing the member full right in the definition of Token_stream.

### 5.8.2 Reading tokens

All the real work is done by get(). If there isn't already a Token in Token_stream::buffer, get() must read characters from cin and compose them into Tokens:
