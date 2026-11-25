# 21.2 Function objects

So, we want to pass a predicate to find_if(), and we want that predicate to compare elements to a value we specify as some kind of argument. In particular, we want to write something like this:

```
void f(list<double>& v, int x)
{
    auto p = find_if(v.begin(), v.end(), Larger_than(31));
    if (p!=v.end()) {
        // ... we found a value > 31 ..
    }

    auto q = find_if(v.begin(), v.end(), Larger_than(x));
    if (q!=v.end()) {
        // ... we found a value > x ...
    }
    // ...
}
```

Obviously, Larger_than must be something that

+   - can be called as a predicate, e.g., pred(first)
+   - can hold a value, such as 31 or x, for use when called

For that we need a “function object”; that is, an object that can behave like a function. We need an object because objects can store data, such as the value with which to compare. For example:

```
class Larger_than {
    int v;
public:
    Larger_than(int vv) : v{vv} {    // store the argument
        bool operator()(int x) const { return x>v; }    // compare
    };
};
```

Interestingly, this definition makes the example above work as specified. Now we just have to figure out why it works. When we say Larger_than(31) we (obviously) make an object of class Larger_than holding 31 in its data member v. For example:

```
find_if(v.begin(),x.end(),Larger_than(31))
```

Here, we pass that object to find_if() as its parameter called pred. For each element of v, find_if() makes a call

```
pred(first)
```

This invokes the call operator, called operator(), for our function object using the argument *first. The result is a comparison of the element’s value, first, with 31.

What we see here is that a function call can be seen as an operator, the “()” operator,” just like any other operator. The “()” operator” is also called the function call operator and the application operator. So () in pred(first) is given a meaning by Larger_than::operator(), just as subscripting in v[i] is given a meaning by vector::operator[].