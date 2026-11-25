This mechanism for keeping track of Variables is what is often called a symbol table and could be radically simplified by the use of a standard library map; see §21.6.1.

# 7.8.2 Introducing names

This is all very good, but unfortunately, it doesn't quite work. By now, that shouldn't come as a surprise. Our first cut never – well, hardly ever – works. Here, we haven't even finished the program – it doesn't yet compile. We have no '=' token, but that's easily handled by adding a case to Token_stream::get() (§7.6.3). But how do we represent let and name as tokens? Obviously, we need to modify get() to recognize these tokens. How? Here is one way:

```
const char name = 'a'; // name token
const char let = 'L'; // declaration token
const string declkey = "let"; // declaration keyword

Token Token_stream::get()
{
    if (full) {
        full = false;
        return buffer;
    }

    char ch;
    cin >> ch;
    switch (ch) {
    // as before

    default:
        if (isalpha(ch)) {
            cin.putback(ch);
            string s;
            cin >> s;
            if (s == declkey) return Token(let); // declaration keyword
            return Token(name,s);
        }
        error("Bad token");
    }
}
```

Note first of all the call isalpha(ch). This call answers the question “Is ch a letter?”: isalpha() is part of the standard library that we get from <std. lib facilities.h>. For more character classification functions, see §11.6. The logic for recognizing names is the same as that for recognizing numbers: find a first character of the