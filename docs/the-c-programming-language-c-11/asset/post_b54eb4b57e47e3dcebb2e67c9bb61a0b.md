
Such a mistake can easily occur when a new enumerator is added during maintenance. Testing for an “impossible” enumerator value is best done separately.

### 9.4.2.1 Declarations in Cases

It is possible, and common, to declare variables within the block of a switch-statement. However, it is not possible to bypass an initialization. For example:

```cpp
void f(int i)
{
    switch (i) {
    case 0:
        int x;            // uninitialized
        int y = 3;        // error: declaration can be bypassed (explicitly initialized)
        string s;         // error: declaration can be bypassed (implicitly initialized)
    case 1:
        ++i;
        ++i;
        s = "nasty!";
    }
}
```

Here, if i==1, the thread of execution would bypass the initializations of y and s, so f() will not compile. Unfortunately, because an int needn’t be initialized, the declaration of x is not an error. However, its use is an error: we read an uninitialized variable. Unfortunately, compilers often give just a warning for the use of an uninitialized variable and cannot reliably catch all such misuses. As usual, avoid uninitialized variables (§6.3.5.1).

If we need a variable within a switch-statement, we can limit its scope by enclosing its declaration and its use in a block. For an example, see print() in §10.2.1.

### 9.4.3 Declarations in Conditions

To avoid accidental misuse of a variable, it is usually a good idea to introduce the variable into the smallest scope possible. In particular, it is usually best to delay the definition of a local variable until one can give it an initial value. That way, one cannot get into trouble by using the variable before its initial value is assigned.

One of the most elegant applications of these two principles is to declare a variable in a condition. Consider:

```cpp
if (double d = print(true)) {
    left /= d;
    break;
}
```

Here, d is declared and initialized and the value of d after initialization is tested as the value of the condition. The scope of d extends from its point of declaration to the end of the statement that the condition controls. For example, had there been an else-branch to the if-statement, d would be in scope on both branches.

The obvious and traditional alternative is to declare d before the condition. However, this opens the scope (literally) for the use of d before its initialization or after its intended useful life:

```cpp
double d;
// ...
d = d;     // oops!
// ...
if (d = print(true)) {
    left /= d;
    break;
}
// ...
d = 2.0;    // two unrelated uses of d
```

In addition to the logical benefits of declaring variables in conditions, doing so also yields the most compact source code.

A declaration in a condition must declare and initialize a single variable or const.

## 9.5 Iteration Statements

A loop can be expressed as a for-, while-, or do-statement:

```
while( condition ) statement
do statement while( expression );
for (for-init-statement condition_opt ; expression_opt ) statement
for (for-declaration ; expression ) statement
```

A for-init-statement must be either a declaration or an expression-statement. Note that both end with a semicolon.

The statement of a for-statement (called the controlled statement or the loop body) is executed repeatedly until the condition becomes false or the programmer breaks out of the loop some other way (such as a break, a return, a throw, or a goto).

More complicated loops can be expressed as an algorithm plus a lambda expression (§11.4.2).

### 9.5.1 Range-for Statements

The simplest loop is a range-for-statement; it simply gives the programmer access to each element of a range. For example:

```cpp
int sum(vector<int>& v)
{
  int s = 0;
  for (int x : v)
     s+=x;
  return s;
}
```

The `for (int x : v)` can be read as “for each element x in the range v” or just “for each x in v.” The elements of v are visited in order from the first to the last.

The scope of the variable naming the element (here, x) is the `for`-statement.

The expression after the colon must denote a sequence (a range); that is, it must yield a value for which we can call `v.begin()` and `v.end()` or `begin(v)` and `end(v)` to obtain an iterator (§4.5).

- [1] The compiler first looks for members `begin` and `end` and tries to use those. If a `begin` or an `end` is found that cannot be used as a range (e.g., because a member `begin` is a variable rather than a function), the range-`for` is an error.

- [2] Otherwise, the compiler looks for a `begin/end` member pair in the enclosing scope. If none is found or if what is found cannot be used (e.g., because the `begin` did not take an argument of the sequence’s type), the range-`for` is an error.

The compiler uses `v` and `v+N` as `begin(v)` and `end(v)` for a built-in array `T v[N]`. The `<iterator>` header provides `begin(c)` and `end(c)` for built-in arrays and for all standard-library containers. For sequences of our own design, we can define `begin()` and `end()` in the same way as it is done for standard-library containers (§4.4.5).

The controlled variable, x in the example, that refers to the current element is equivalent to `*p` when using an equivalent `for`-statement:

```cpp
int sum2(vector<int>& v)
{
    int s = 0;
    for (auto p = begin(v); p != end(v); ++p)
        s += *p;
    return s;
}
```

If you need to modify an element in a range-`for` loop, the element variable should be a reference. For example, we can increment each element of a `vector` like this:

```cpp
void incr(vector<int>& v)
{
    for (int& x : v)
        ++x;
}
```

References are also appropriate for elements that might be large, so that copying them to the element value could be costly. For example:

```cpp
template<class T> T accum(vector<T>& v)
{
    T sum = 0;
    for (const T& x : v)
        sum += x;
    return sum;
}
```

Note that a range-`for` loop is a deliberately simple construct. For example, using it you can’t touch two elements at the same time and can’t effectively traverse two ranges simultaneously. For that we need a general `for`-statement.

Section **9.5.2** for Statements 235

### 9.5.2 for Statements

There is also a more general **for**-statement allowing greater control of the iteration. The loop variable, the termination condition, and the expression that updates the loop variable are explicitly presented "up front" on a single line. For example:

```cpp
void f(int v[], int max)
{
    for (int i = 0; i <= max; ++i)
        v[i] = i * i;
}
```

This is equivalent to

```cpp
void f(int v[], int max)
{
    int i = 0; // introduce loop variable
    while (i <= max) { // test termination condition
        v[i] = i * i; // execute the loop body
        ++i; // increment loop variable
    }
}
```

A variable can be declared in the initializer part of a **for**-statement. If that initializer is a declaration, the variable (or variables) it introduced is in scope until the end of the **for**-statement.

It is not always obvious what is the right type to use for a controlled variable in a *for* loop, so **auto** often comes in handy:

```cpp
for (auto p = begin(c); p != end(c); ++p) {
    // ... use iterator p for elements in container c ...
}
```

If the final value of an index needs to be known after exit from a **for**-loop, the index variable must be declared outside the **for**-loop (e.g., see §9.6).

If no initialization is needed, the initializing statement can be empty.

If the expression that is supposed to increment the loop variable is omitted, we must update some form of loop variable elsewhere, typically in the body of the loop. If the loop isn’t of the simple "introduce a loop variable, test the condition, update the loop variable" variety, it is often better expressed as a *while*-statement. However, consider this elegant variant:

```cpp
for (string s; cin >> s)
    v.push_back(s);
```

Here, the reading and testing for termination are combined in `cin >> s`, so we don’t need an explicit loop variable. On the other hand, the use of **for**, rather than *while*, allows us to limit the scope of the "current element," *s*, to the loop itself (the **for**-statement).

A **for**-statement is also useful for expressing a loop without an explicit termination condition:

```cpp
for (;;) { // "forever"
    // ...
}
```
