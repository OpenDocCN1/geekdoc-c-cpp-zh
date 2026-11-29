```
template<typename... Var>
void aigo(int s, Var... v)
{
    auto helper = [&](s,...)] { return s<*(h1(v...)*h2(v...)); }
    // ...
}
```

Beware that is is easy to get too clever about capture. Often, there is a choice between capture and argument passing. When that's the case, capture is usually the least typing but has the greatest potential for confusion.

# **11.4.3.1  Lambda and Lifetime**

A lambda might outlive its caller. This can happen if we pass a lambda to a different thread or if the callee stores away the lambda for later use. For example:

```
void setup(Menu& m)
{
    // ...
    Point p1, p2, p3;
    // compute positions of p1, p2, and p3
    m.add("draw triangle", [m&]{ m.draw(p1, p2, p3); });    // probable disaster
    // ...
}
```

Assuming that **add()** is an operation that adds a (name,action) pair to a menu and that the **draw()** operation makes sense, we are left with a time bomb: the **setup()** completes and later – maybe minutes later – a user presses the **draw triangle** button and the lambda tries to access the long-gone local variables. A lambda that wrote to a variable caught by reference would be even worse in that situation.

If a lambda might outlive its caller, we must make sure that all local information (if any) is copied into the closure object and that values are returned through the **return** mechanism (§12.1.4) or through suitable arguments. For the **setup()** example, that is easily done:

```
m.add("draw triangle", [=]{ m.draw(p1, p2, p3); });
```

Think of the capture list as the initializer list for the closure object and **[=]** and **[&]** as short-hand notation (§11.4.1).

# **11.4.3.2  Namespace Names**

We don't need to "capture" namespace variables (including global variables) because they are always accessible (provided they are in scope). For example:

```
template<typename U, typename V>
ostream& operator<<(ostream& os, const pair<U, V>& p)
{
    return os << "[" << p.first << "," << p.second << "]";
}
```