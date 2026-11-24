```
while (cin) cout << "=" << expression() << '\n'; // version 1
```

Now, entering the exact sequence of characters as before, we get

```
2
3
4
= 2
5+6+7
= 5
x
Bad token
```

Strange! Try to figure out what the program did. We tried another few examples, but let's just look at this. This is a puzzle:

+   Why didn't the program respond after the first 2 and 3 and the newlines?
+   Why did the program respond with 2, rather than 4, after we entered 4?
+   Why did the program answer 5, rather than 18, after 5+6+7?

There are many possible ways of proceeding from such mysterious results. We'll examine some of those in the next chapter, but here, let's just think. Could the program be doing bad arithmetic? That's most unlikely; the value of 4 isn't 2, and the value of 5+6+7 is 18 rather than 5. Consider what happens when we enter 1 2 3 4+5 6+7 8+9 10 11 12 followed by a newline. We get

```
1 2 3 4+5 6+7 8+9 10 11 12
=
1
= 4
= 6
= 8
= 10
```

Huh? No 2 or 3. Why 4 and not 9 (that is, 4+5)? Why 6 and not 13 (that is, 6+7)? Look carefully: the program is outputting every third token! Maybe the program "eats" some of our input without evaluating it? It does. Consider expression():

```
double expression()
{
    double left = term();    // read and evaluate a Term
    Token t = get_token();   // get the next token
    while(true) {
        switch(t.kind) {
```