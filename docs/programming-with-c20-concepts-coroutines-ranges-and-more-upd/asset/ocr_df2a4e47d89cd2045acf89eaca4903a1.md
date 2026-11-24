```
void Use()
{
    constexpr Point p = move({2, 2}, 3, 2);
    printf("%x:%lf y:%f\n", p.GetX(), p.GetY());
}
```

The code listing has two constexpr-methods that return void: SetX and SetY. Before C++14, these two methods were not allowed because void was not a literal type. With the change in C++14, we can use more normal constructs in a constexpr -context.

Since C++14, more than one return statement is allowed. This removes the urge for recursive functions and makes constexpr-functions look much more like regular run-time functions. We can also now have throw in a constexpr function, but only in the run-time path. What does that mean? See the example below first.

```
constexpr double divide(int a, int b)
{
    if (b == 0) {
        // If not 0 at compile-time, it is fine
        throw std::overflow_error("Divide by zero");
    }

    return a / b;
}

int main()
{
    constexpr auto goodConstexpr = divide(3, 2);
    auto        badRunTime  = divide(3, 0);
}
```

We have a function divide that divides two numbers a and b. As we all know, only Chuck Norris can divide by zero, but I'm not Chuck. A potential division by zero is caught in divide, and an exception is thrown if someone calls divide with zero. Due to the dual nature of divide, the input values, more precisely the value of b