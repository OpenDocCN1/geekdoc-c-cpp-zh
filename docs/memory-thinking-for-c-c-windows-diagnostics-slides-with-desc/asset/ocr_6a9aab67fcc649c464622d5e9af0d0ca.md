![](bbox=[0.135, 0.155, 0.865, 0.505])

Compared to pointer casting, the general template code enforces type safety by checking the required operations and compatible types.

The code example:

```
struct S
{
    S(int _val) : val(_val) {}
    S operator+(const S &s) const {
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