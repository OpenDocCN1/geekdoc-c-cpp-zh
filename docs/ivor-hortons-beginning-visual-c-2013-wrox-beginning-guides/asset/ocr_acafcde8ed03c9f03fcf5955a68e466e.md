This produces the output:

```
For numbers 17719 and 18979 the highest common factor is 29
For numbers 9001891 and 9961 the highest common factor is 103
For numbers 7932729108943 and 483489887381237 the highest common factor is 941
```

# How It Works

You define a wrapper with the name `hcf` for a lambda expression that calculates the HCF at global scope:

```
std::function<long long(long long,long long)> hcf =
    [&] (long long m, long long n) mutable ->long long{
        if(m < n) return hcf(n,m);
        long long remainder(m%n);
        if(0 == remainder) return n;
        return hcf(n, remainder));
    };
```

The lambda needs to refer to `hcf` in order to work, and because this is defined outside the scope of the lambda, you cannot use a regular function pointer for `hcf`.

The lambda expression has two parameters of type `long long` and returns a value of type `long long`, so `hcf` is of type:

```
function<long long(long long, long long)>
```

The lambda expression uses Euclid's method for finding the highest common factor for two integer values. This involves dividing the larger number by the smaller number, and if the remainder is zero, the HCF is the smaller number. If the remainder is non-zero, the process continues by dividing the previous smaller number by the remainder, and this is repeated until the remainder is zero.

The code for the lambda expression assumes `m` is the larger of the two numbers that are passed as arguments, so if it isn't, it calls `hcf()` with the arguments reversed. If the first argument is the larger number, the remainder after dividing `m` by `n` is calculated. If the remainder is zero, then `n` is the highest common factor and is returned. If the remainder is not zero, `hcf()` is called with `n` and the remainder.

The first statement in `main()` assumes a stateless lambda as the `showHCF` pointer:

```
auto showHCF = [] (long long a, long long b) {
    std::cout << "For numbers " << a << " and " << b << " the highest common factor is " << hcf(a, b) << std::endl;
};
```

This block outputs the values for which the HCF is requested together with the HCF produced using the `hcf` object. The rest of `main()` calls this lambda through the `showHCF` function pointer three times to produce the results that you see. The results show that the lambda pointed to by `hcf` does indeed produce the highest common factor for its arguments.

You can use the `function<>` class template to specify the type for a function parameter. This enables you to define a function with a parameter for which you can supply an argument that can be a function object, a lambda expression, or a normal function pointer.