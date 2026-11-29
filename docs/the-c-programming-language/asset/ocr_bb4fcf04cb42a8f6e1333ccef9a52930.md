```
template<class Target, class Source>
Target narrow_cast(Source v)
{
    auto r = static_cast<Target>(v);                // convert the value to the target type
    if (static_cast<Source>(r) != v)
        throw runtime_error("narrow_cast<->() failed");
    return r;
}
```

That is, if I can convert a value to the target type, convert the result back to the source type, and get back the original value, I’m happy with the result. That is a generalization of the rule the language applies to values in {} initialization (§6.3.5.2). For example:

```
void test(double d, int i, char* p)
{
    auto c1 = narrow_cast<char>(64);
    auto c2 = narrow_cast<char>(-64);                 // will throw if chars are unsigned
    auto c3 = narrow_cast<char>(264);                 // will throw if chars are 8-bit and signed

    auto d1 = narrow_cast<double>(1/3.0F);  // OK
    auto d2 = narrow_cast<float>(1/3.0);     // will probably throw

    auto c4 = narrow_cast<char>(i);           // may throw
    auto i2 = narrow_cast<float>(d);          // may throw

    auto p1 = narrow_cast<char*>(i);         // compile-time error
    auto i1 = narrow_cast<int*>(p);          // compile-time error

    auto d2 = narrow_cast<double>(i);        // may throw (but probably will not)
    auto i2 = narrow_cast<int>(d);           // may throw
}
```

Depending on your use of floating-point numbers, it may be worthwhile to use a range test for floating-point conversions, rather than !=. That is easily done using specializations (§25.3.4.1) or type traits (§35.4.1).

# 11.5.1 Construction

The construction of a value of type T from a value e can be expressed by the notation T(e) (§1so.8.5.4). For example:

```
auto d1 = double{2};       // d1==2.0
double d2 {double{2}/4};   // d1==0.5
```

Part of the attraction of the T(v) notation is that it will perform only “well-behaved” conversions. For example: