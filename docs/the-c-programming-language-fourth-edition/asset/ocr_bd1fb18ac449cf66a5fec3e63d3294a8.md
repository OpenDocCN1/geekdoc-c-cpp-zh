```
while (first!=last) {
s = op(s, *first);
++first;
}
return s;
}
```

# 704 Generic Programming

# Chapter 24

We now use the argument op to combine element values with the accumulator. For example: `double ad[] = {1,2,3,4};`

```
double s1 = accumulate(ad,ad+4,0.0,std::plus<double>);
```

// as before

```
double s2 = accumulate(ad,ad+4,1.0,std::multiply<double>);
```

The standard library provides common operations, such as plus and multiply, as function objects to be used as arguments. Here, we see the utility of having the caller supply the initial value: 0 and *

don't go well together for accumulation. The standard library offers a further generalization of accumulate() that allows a user to provide an alternative to = for combining the result of the “addition” and the accumulator is (§40.6).

Lifting is a skill that requires knowledge of an application domain and some experience. The most important single guide for designing algorithms is to lift them from concrete examples without adding features (notation or run-time cost) that would impair their use. The standard-library algorithms are the results of lifting done with great attention to performance issues.