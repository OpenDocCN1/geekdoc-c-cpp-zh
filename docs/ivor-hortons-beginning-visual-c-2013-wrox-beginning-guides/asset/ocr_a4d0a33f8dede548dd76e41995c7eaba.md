This is quite useful, but there's a much more powerful capability. An extension to the functional header defines the function<> class template that you can use to define a wrapper for a function object; this includes a lambda expression. The function<> template is referred to as a polymorphic function wrapper because an instance of the template can wrap a variety of function objects with a given parameter list and return type. I won't discuss all the details of the function<> class template, but I'll just show how you can use it to wrap a lambda expression. Using the function<> template to wrap a lambda effectively gives a name to the lambda, which not only provides the possibility of recursion within a lambda expression, it also allows you to use the lambda in multiple statements or pass it to several different functions. The same function wrapper could also wrap different lambda expressions at different times.

To create a wrapper object from the function<> template you need to supply information about the return type, and the types of any parameters, to a lambda expression. Here's how you could create an object of type function that can wrap a function object that has one parameter of type double and returns a value of type int:

```
std::function<int(double)> f = [] (double x) ->int { return static_cast<int>(x*x); };
```

The type specification for the function template is the return type for the function object to be wrapped, followed by its parameter types between parentheses, and separated by commas. Let's try a working example that uses the basic capability that is built into the C++ language as well as the function<> template.

# TRY IT OUT Recursion in a Lambda Expression

This example will find the highest common factor (HCF) for a pair of integer values. The HCF is the largest number that will divide exactly into both integers. The HCF is also called the greatest common divisor (GCD). Here's the code:

```
// Ex10_16.cpp Wrapping a lambda expression
#include iostream
#include <functional>

// Global wrapper for lambda expression computing HCF
std::function<long(long,long,long long)> hcf =
    [](long m, long n, long long) mutable ->long long{
        if(n == 0) return hcf(m,n);
        long long remainder = m%n;
        if(0 == remainder) return n;
        return hcf(n, remainder);
    };

int main()
{
    // A lambda expression assigned to a function pointer
    // that outputs the highest common factor of the arguments
    auto showHCF = [](long a, long long b){
        std::cout << "For numbers " << a << " and " << b
                  << " the highest common factor is " << hcf(a, b) << std::endl;
    };

    long long a {177195L}, b {108795L};
    showHCF(a,b);
    showHCF(103LL*53*17*97, 31L*29*103);
    showHCF(53LL*941*557*43*29*229, 83LL*89*941*11*17*863*431);
}
```