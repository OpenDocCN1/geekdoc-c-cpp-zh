# 23.5.3.1 Ambiguity Resolution

We could resolve the two ambiguities by explicit qualification:

```
void f()
{
    max<int>('a','1');    // max<int>(int('a'),1)
    max<double>(2.7,4);   // max<double>(2.7,double(4))
}
```

Alternatively, we could add suitable declarations:

```
inline int max(int l, int t) { return max<int>(l,t); }
inline double max(int l, double d) { return max<double>(l,d); }
inline double max(double d, int t) { return max<double>(d,t); }
inline double max(double d1, double d2) { return max<double>(d1,d2); }
```

```
void g()
{
    max('a',1);   // max(int('a'),1)
    max(2.7,4);   // max(2.7,4)
}
```

For ordinary functions, ordinary overloading rules (§12.3) apply, and the use of inline ensures that no extra overhead is imposed.

The definition of max() is trivial, so we could have implemented the comparison directly rather than calling a specialization of max(). However, using an explicit specialization of the template is an easy way of defining such resolution functions and can help maintenance by avoiding almost identical code in several functions.

# 23.5.3.2 Argument Substitution Failure

When looking for a best match for a set of arguments for a function template, the compiler considers whether the argument can be used in the way required by the complete function template declaration (including the return type). For example:

```
template<typename Iter>
typename Iter::value_type mean(Iter first, Iter last);
```

```
void f(vector<int>& v, int* p, int n)
{
    auto x = mean(v.begin(),v.end()); // OK
    auto y = mean(p,p+n);    // error
}
```

Here, the initialization of x succeeds because the arguments match and vector<int>::iterator has a member called value_type. The initialization of y fails because even though the arguments match, int* does not have a member called value_type, so we cannot say:

```
int::value_type mean(int*, int*);    // int* does not have a member called value_type
```

However, what if there were another definition of mean()?