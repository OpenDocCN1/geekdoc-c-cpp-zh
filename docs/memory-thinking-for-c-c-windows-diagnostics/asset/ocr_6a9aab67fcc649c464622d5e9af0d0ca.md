# # Type Safety

```
```cpp
template <typename T>
T add (const T& op1, const T& op2)
{
    return op1 + op2;
}

void foo()
{
    add(struct M(1), struct M(2));
}
```
```

```
```cpp
struct S
{
    S(int _val) : val(_val) {}
    S operator+(const S & s) const {
        return S(val + s.val);
    }
    int val;
};

struct M
{
    M(int _val) : val(_val) {}
    int val;
};
```
```

Compared to pointer casting, the general template code enforces type safety by checking the required operations and compatible types.

The code example:

```
```cpp
struct S
{
    S(int _val) : val(_val) {}
    S operator+(const S& s) const {
        return S(val + s.val);
    }
    int val;
};

struct M
{
    M(int _val) : val(_val) {}
    int val;
};
```
```