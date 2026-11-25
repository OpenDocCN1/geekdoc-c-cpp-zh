
These rules lead to the simplest, least error-prone, and most efficient code. By “very small” we mean one or two ints, one or two doubles, or something like that. If we see an argument passed by non-const reference, we must assume that the called function will modify that argument.

That third rule reflects that you have a choice when you want to use a function to change the value of a variable. Consider:

```cpp
int incr1(int a) { return a+1; } // return the new value as the result
void incr2(int& a) { ++a; } // modify object passed as reference

int x = 7;
x = incr1(x); // pretty obvious
incr2(x); // pretty obscure
```

Why do we ever use non-const reference arguments? Occasionally, they are essential

- For manipulating containers (e.g., vector) and other large objects
- For functions that change several objects (we can have only one return value)

For example:

```cpp
void larger(vector<int>& v1, vector<int>& v2)
// make each element in v1 the larger of the corresponding
// elements in v1 and v2;
// similarly make each element of v2 the smaller

{
if (v1.size()!=v2.size()) error("larger(): different sizes");
for (int i=0; i<v1.size(); ++i)
if (v1[i]<v2[i])
swap(v1[i],v2[i]);
}

void f()
{
vector<int> vx;
vector<int> vy;
// read vx and vy from input
larger(vx,vy);
// ...
}
```

Using pass-by-reference arguments is the only reasonable choice for a function like larger().

It is usually best to avoid functions that modify several objects. In theory, there are always alternatives, such as returning a class object holding several values. However, there are a lot of programs “out there” expressed in terms of functions that modify one or more arguments, so you are likely to encounter them. For example, in Fortran – the major programming language used for numerical calculation for about 50 years – all arguments are traditionally passed by reference. Many numeric programmers copy Fortran designs and call functions written in Fortran. Such code often uses pass-by-reference or pass-by-const-reference. If we use a reference simply to avoid copying, we use a const reference. Consequently, when we see a non-const reference argument, we assume that the function changes the value of its argument; that is, when we see a pass-by-non-const-reference we assume that not only can that function modify the argument passed, but it will, so that we have to look extra carefully at the call to make sure that it does what we expect it to.

### 8.5.7 Argument checking and conversion

Passing an argument is the initialization of the function’s formal argument with the actual argument specified in the call. Consider:

```cpp
void f(T x);
f(y);
T x = y;        // initialize x with y (see §8.2.2)
```

The call f(y) is legal whenever the initialization T x=y is, and when it is legal both xs get the same value. For example:

```cpp
void f(double x);
void g(int y)
{
    f(y);
    double x = y;   // initialize x with y (see §8.2.2)
}
```

Note that to initialize x with y, we have to convert an int to a double. The same happens in the call of f(). The double value received by f() is the same as the one stored in x.
Conversions are often useful, but occasionally they give surprising results (see §3.9.2). Consequently, we have to be careful with them. Passing a double as an argument to a function that requires an int is rarely a good idea:

```cpp
void ff(int x);

void gg(double y)
{
    ff(y);     // how would you know if this makes sense?
    int x = y; // how would you know if this makes sense?
}
```

If you really mean to truncate a double value to an int, say so explicitly:

```cpp
void ggg(double x)
{
    int x1 = x;        // truncate x
    int x2 = int(x);
    int x3 = static_cast<int>(x); // very explicit conversion (§17.8)

    ff(x1);
    ff(x2);
    ff(x3);

    ff(x);
    ff(int(x));        // truncate x
    ff(static_cast<int>(x)); // very explicit conversion (§17.8)
}
```

That way, the next programmer to look at this code can see that you thought about the problem.

### 8.5.8 Function call implementation

But how does a computer really do a function call? The expression(), term(), and primary() functions from Chapters 6 and 7 are perfect for illustrating this except for one detail: they don’t take any arguments, so we can’t use them to explain how arguments are passed. But wait. They must take some input; if they didn’t, they couldn’t do anything useful. They do take an implicit argument: they use a Token_stream called ts to get their input; ts is a global variable. That’s a bit sneaky. We can improve these functions by letting them take a Token_stream& argument. Here they are with a Token_stream& parameter added and everything that doesn’t concern function call implementation removed.

First, expression() is completely straightforward; it has one argument (ts) and two local variables (left and t):

```cpp
double expression(Token_stream& ts)
{
    double left = term(ts);
    Token t = ts.get();
    // ...
}
```

Second, term() is much like expression(), except that it has an additional local variable (d) that it uses to hold the result of a divisor for '/':

```cpp
double term(Token_stream& ts)
{
    double left = primary(ts);
    Token t = ts.get();
    // ...
    case '/':
    {
        double d = primary(ts);
        // ...
    }
    // ...
}
```

Third, primary() is much like term() except that it doesn't have a local variable left:

```cpp
double primary(Token_stream& ts)
{
    Token t = ts.get();
    switch (t.kind) {
    case '(':
    {
        double d = expression(ts);
        // ...
    }
    // ...
    }
}
```

Now they don't use any “sneaky global variables” and are perfect for our illustration: they have an argument, they have local variables, and they call each other.

You may want to take the opportunity to refresh your memory of what the complete expression(), term(), and primary() look like, but the salient features as far as function call are concerned are presented here.

When a function is called, the language implementation sets aside a data structure containing a copy of all its parameters and local variables. For example, when expression() is first called, the compiler ensures that a structure like this is created:

| ts |
|---|
| left |
| t |
| Implementation stuff |

The “implementation stuff” varies from implementation to implementation, but that’s basically the information that the function needs to return to its caller and to return a value to its caller. Such a data structure is called a function activation record, and each function has its own detailed layout of its activation record. Note that from the implementation’s point of view, a parameter is just another local variable.

So far, so good, and now expression() calls term(), so the compiler ensures that an activation record for this call of term() is generated:

| Call of expression() | ts | left | t | | Implementation stuff |
|---|---|---|---|---|---|
| Call of term() | ts | left | t | d | Implementation stuff |

Note that term() has an extra variable d that needs to be stored, so we set aside space for that in the call even though the code may never get around to using it. That’s OK. For reasonable functions (such as every function we directly or indirectly use in this book), the run-time cost of laying down a function activation record doesn’t depend on how big it is. The local variable d will be initialized only if we execute its case '.'.

Now term() calls primary() and we get

| Call of expression() | ts | left | t | Implementation stuff |
|---|---|---|---|---|
| Call of term() | ts | left | t | d | Implementation stuff |
| Call of primary() | ts | t | d | Implementation stuff |
| | | | | Direction of stack growth |

This is starting to get a bit repetitive, but now primary() calls expression():

| Call of expression() | ts | left | t | Implementation stuff |
|---|---|---|---|---|
| Call of term() | ts | left | t | d | Implementation stuff |
| Call of primary() | ts | t | d | Implementation stuff |
| Call of expression() | ts | left | t | Implementation stuff |
| | | | | Direction of stack growth |
