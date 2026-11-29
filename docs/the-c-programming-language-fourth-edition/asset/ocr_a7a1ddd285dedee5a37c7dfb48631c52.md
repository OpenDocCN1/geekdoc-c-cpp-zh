```
{
typename Iter::value_type = *first;
// ...
}
```

```
template<typename T>
T* mean(T*,T*); // #2
```

# Section 23.5.3.2

# Argument Substitution Failure

693

```
void f(vector<int>& v, int* p, int n)
{
auto x = mean(v.begin(),v.end());
// OK: call #1
auto y = mean(p,p+n);
// error : ambiguous
}
```

The declaration of mean() #1 is fine for mean(p,p+n). The compiler does not start to instantiate the body of that mean() and eliminate it because of the type error.

Here, the result is an ambiguity error. Had mean() #2 not been present, declaration #1 would have been chosen and we would have suffered an