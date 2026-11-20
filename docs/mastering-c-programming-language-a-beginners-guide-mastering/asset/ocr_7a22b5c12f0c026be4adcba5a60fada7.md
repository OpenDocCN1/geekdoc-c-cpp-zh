# Example:

```
int g(int j)
{
    switch (j) {
    case 1:
        [[fallthrough]];
        [[likely]] case 2 : return 1;
    }
    return 2;
}
```

+   7. no_unique_address: Indicates that this data member does not need to have a unique address from the rest of its class's non-static data members. This indicates that if a class has an empty type, the compiler can optimize it via empty base optimization.

# Example:

```
struct Empty {
};

struct Y {
    int j;
    Empty e;
};

struct Z {
    int j;
    [[no_unique_address]] Empty d;
};

int main()
{
}
```