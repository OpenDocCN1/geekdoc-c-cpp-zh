# 16.4.1 Span

Most of the uses of pointer involve keeping track of the number of elements that a pointer points to. Most of the problems that don't relate to ownership come from getting the number of elements wrong. So, we apply the obvious remedy: a "pointer" that keeps track of the number of its elements. That type is called span. For example:

```
int arr[8];
span sp(arr); // a span<int> that points to 8 ints
```

or graphically:

![](bbox=[0.11, 0.28, 0.89, 0.37])

Here, spn was defined without mentioning the element type or the number of elements, those were deduced from the definition of arr. We don't always have that information available and we don't always want all of an array. Then, we must be explicit:

```
const int max = 1024;
int buf[max];
span<int> sp(buf,max/2); // first half of buf
```

With span, we can get range checking and range-for:

```
void test(span<int> s)
{
    cout << "size: " << s.size() << "\n";
    for (int x : s)
        cout << x << "\n";
    try {
        int y = s[size()];
    }
    catch (...) {
        cout << "we have range checking\n";
        return;
    }
    cout << "no range checking! Boo Hoo\n";
    terminate(); // exit the program
}
```

Unfortunately, std::span is not guaranteed to range check, though the version in PPP_support does.

# 16.4.2 array

The built-in array converts to a pointer at the slightest provocation. The resulting pointer lacks size information and can be confused with pointers that need to be deleted. However, the standard library provides an array type that doesn't implicitly produce a pointer. For example: