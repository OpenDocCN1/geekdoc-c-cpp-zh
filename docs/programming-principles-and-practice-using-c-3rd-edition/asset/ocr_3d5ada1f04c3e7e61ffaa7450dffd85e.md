```
double fct(int a, double d);        // declaration of fct (no body)
double fct(int a, double d)         // definition of fct
{
    return a+d;
}
```

A definition contains the function body (the statements to be executed by a call), whereas a declaration that isn't a definition just has a semicolon. Parameters are often called *formal arguments*. If you don't want a function to take arguments, just leave out the formal arguments. For example:

```
int current_power();        // current_power doesn't take an argument
```

If you don't want to return a value from a function, give void as its return type. For example:

```
void increase_power(int level);     // increase_power(void) doesn't return a value
```

Here, void means “doesn't return a value” or “return nothing.”

You can name a parameter or not as it suits you in both declarations and definitions. For example:

```
int my_find(vector<string>& vs, string s, int hint);        // naming arguments: search starting from hint
int my_find(vector<string>&, string, int);                  // not naming arguments
```

In declarations, formal argument names are not logically necessary, just very useful for writing good comments. From a compiler's point of view, the second declaration of my_find() is just as good as the first: it has all the information necessary to call my_find().

Usually, we name all the arguments in the definition. For example:

```
int my_find(vector<string>& vs, string s, int hint)
// look for s in vs starting at hint
{
    if (hint<0 || vs.size()<=hint)
        hint = 0;
    for (int i = hint; i<vs.size(); ++i)        // search starting from hint
        if (vs[i]==s)
            return i;
    for (int i = 0; i<hint; ++i)                // if we didn't find s, so search before hint
        if (vs[i]==s)
            return i;
    return -1;
}
```

The hint complicates the code quite a bit, but the hint was provided under the assumption that users could use it to good effect by knowing roughly where in the vector a string will be found. However, imagine that we had used my_find() for a while and then discovered that callers rarely used hint well, so that it actually hurts performance. Now we don't need hint anymore, but there is lots of code “out there” that calls my_find() with a hint. We don't want to rewrite that code (or can't because it is someone else's code), so we don't want to change the declaration(s) of my_find(). Instead, we just don't use the last argument. Since we don't use it we can leave it unnamed: