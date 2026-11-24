```
void f()
{
    fill(buf, 'x');       // for fill(), T is char and N is 1024
                           // because that's what buf has
    fill(b2,0.0);         // for fill(), T is double and N is 10
                           // because that's what b2 has
}
```

Technically, fill(buf,'x') is shorthand for fill<char,1024>(buf,'x'), and fill(b2,0) is shorthand for fill<double,10>(b2,0), but fortunately we don't often have to be that specific. The compiler figures it out for us.

# 19.3.6 Generalizing vector

When we generalized vector from a class “vector of double” to a template “vector of T”, we didn’t review the definitions of push_back(), resize(), and reserve(). We must do that now because as they are defined in §19.2.2 and §19.2.3 they make assumptions that are true for doubles, but not true for all types that we’d like to use as vector element types:

+   - How do we handle a vector<X> where X doesn’t have a default value?
+   - How do we ensure that elements are destroyed when we are finished with them?

Must we solve those problems? We could say, “Don’t try to make vectors of types without default values” and “Don’t use vectors for types with destructors in ways that cause problems.” For a facility that is aimed at “general use,” such restrictions are annoying to users and give the impression that the designer hasn’t thought the problem through or doesn’t really care about users. Often, such suspicions are correct, but the designers of the standard library didn’t leave these warts in place. To mirror the standard library vector, we must solve these two problems.

We can handle types without a default by giving the user the option to specify the value to be used when we need a “default value”:

```
template<class T> void vector<T>::resize(int newsize, T def = T());
```

That is, use T() as the default value unless the user says otherwise. For example:

```
vector<double> v1;
v1.resize(100);       // add 100 copies of double(), that is, 0.0
v1.resize(200, 0.0);  // add 100 copies of 0.0 — mentioning 0.0 is redundant
v1.resize(300, 1.0);  // add 100 copies of 1.0
```