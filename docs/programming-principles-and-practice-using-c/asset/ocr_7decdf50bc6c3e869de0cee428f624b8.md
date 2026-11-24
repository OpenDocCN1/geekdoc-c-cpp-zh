```
```cpp
void f(vector<double>& vd, int* p, int n)
{
    double sum = accumulate(vd.begin(), vd.end(), 0.0);
    int sum2 = accumulate(p,p+n,0);
}
```
```

The type of the result (the sum) is the type of the variable that accumulate() uses to hold the accumulator. This gives a degree of flexibility that can be important. For example:

```
```cpp
void f(int* p, int n)
{
    int s1 = accumulate(p, p+n, 0);        // sum into an int
    long sl = accumulate(p, p+n, long(0)); // sum the ints into a long
    double s2 = accumulate(p, p+n, 0.0);   // sum the ints into a double
}
```
```

A long has more significant digits than an int on some computers. A double can represent larger (and smaller) numbers than an int, but possibly with less precision. We'll revisit the role of range and precision in numerical computations in Chapter 24.

![](bbox=[0.1, 0.5, 0.15, 0.53])

Using the variable in which you want the result as the initializer is a popular idiom for specifying the type of the accumulator:

```
```cpp
void f(vector<double>& vd, int* p, int n)
{
    double s1 = 0;
    s1 = accumulate(vd.begin(), vd.end(), s1);
    int s2 = accumulate(vd.begin(), vd.end(), s2); // oops
    float s3 = 0;
    accumulate(vd.begin(), vd.end(), s3);          // oops
}
```
```

![](bbox=[0.1, 0.72, 0.15, 0.75])

Do remember to initialize the accumulator and to assign the result of accumulate() to the variable. In this example, s2 was used as an initializer before it was itself initialized; the result is therefore undefined. We passed s3 to accumulate() (pass-by-value; see §8.5.3), but the result is never assigned anywhere; that compilation is just a waste of time.

# 21.5.2 Generalizing accumulate()

So, the basic three-argument accumulate() adds. However, there are many other useful operations, such as multiply and subtract, that we might like to do on a se-