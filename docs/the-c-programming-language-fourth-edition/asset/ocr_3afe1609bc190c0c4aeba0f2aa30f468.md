```
// OK
ptg10564057
f2(2); // syntax error
f2(2); // call f(2,1);
template<typename T1 = int, typename T2>
class X1 {
// error : default argument not trailing
// ...
};
```

```
template<typename T1 = int, typename T2 = double>
class X2 {
// OK
// ...
};
```

```
X2<float> v1; // syntax error
X2<float> v2; // v2 is an X2<float,double>
```

Not allowing an “empty” argument to mean “use the default” was a deliberate tradeoff between flexibility and the opportunity for obscure errors.

# 730 Specialization

# Chapter