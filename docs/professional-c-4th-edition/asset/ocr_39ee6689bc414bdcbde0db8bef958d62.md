the discussion with a simple example that calculates the factorial of a number at compile time and makes the result available as a simple constant at run time.

# # Factorial at Compile Time

Template metaprogramming allows you to perform calculations at compile time instead of at run time. The following code is a small example that calculates the factorial of a number at compile time. The code uses template recursion, explained earlier in this chapter, which requires a recursive template and a base template to stop the recursion. By mathematical definition, the factorial of 0 is 1, so that is used as the base case.

```
```cpp
template<unsigned char f>
class Factorial
{
public:
    static const unsigned long long val = (f * Factorial<f - 1>::val);
};

template<>
class Factorial<0>
{
public:
    static const unsigned long long val = 1;
};

int main()
{
    cout << Factorial<6>::val << endl;
    return 0;
}
```
```

This calculates the factorial of 6, mathematically written as 6!, which is 1x2x3x4x5x6 or 720.

> > NOTE It is important to keep in mind that the factorial calculation is happening at compile time. At run time, you simply access the compile-time calculated value through ::val, which is just a static constant value.

For this specific example of calculating the factorial of a number at compile time, you don't necessarily need to use template metaprogramming. Since the introduction of constexpr, it can be written as follows without any templates, though the template implementation still serves as a good example on how to implement recursive templates.

```
```cpp
constexpr unsigned long long factorial(unsigned char f)
{
    if (f == 0) {
        return 1;
    } else {
        return f * factorial(f - 1);
    }
}
```
```