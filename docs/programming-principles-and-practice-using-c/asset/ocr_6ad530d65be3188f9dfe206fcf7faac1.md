```
while (cin) {
    cout << prompt;
    Token t = ts.get();
    while ((t.kind == print) t=ts.get()); // first discard all "prints"
    if (t.kind == quit) return; // quit
    ts.putback(t);
    cout << result << expression() << endl;
}

int main()
try {
    calculate();
    keep_window_open(); // cope with Windows console mode
    return 0;
}
catch (runtime_error& e) {
    cerr << e.what() << endl;
    keep_window_open("~~");
    return 1;
}
catch (...) {
    cerr << "exception \n";
    keep_window_open("~~");
    return 2;
}
```

This reflects the structure much more directly and is therefore easier to understand.

# 7.6.3 Code layout

Looking through the code for ugly code, we find

```
switch (ch) {
case 'q': case ';': case '%': case '(': case ')': case '+': case '-': case '*': case '/':
    return Token(ch); // let each character represent itself
```

This wasn't too bad before we added 'q', 'r', and '%', but now it's beginning to become obscure. Code that is hard to read is where bugs can more easily hide. And yes, a potential bug lurks here! Using one line per case and adding a couple of comments help. So, Token_stream::get() becomes