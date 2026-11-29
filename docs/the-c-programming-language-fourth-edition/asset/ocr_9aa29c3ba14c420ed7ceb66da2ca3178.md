```
sort(v.begin(),v.end(),[](int x, int y) { return abs(x)<abs(y); });
// sort t absolute values
// ...
}
```

If we want to access local names, we have to say so or get an error:

```
void f(vector<int>& v)
{
bool sensitive = true;
// ...
sort(v.begin(),v.end(),
[](int x, int y) { return sensitive ? x<y : abs(x)<abs(y); }
// error : can't access sensitive
);
}
}
```

I used the *lambda introducer* []. This is the simplest lambda introducer and does not allow the lambda to refer to names in the calling environment. The first character of a lambda expression is always [. A lambda introducer can take various forms:

# 294 Select Operations

# Chapter 11