```
ptg10564057
return std::get<0>(t);
// get first element of t (§34.2.4.2)
}
template<typename Head, typename... Tail>
tuple<T&...> tail(tuple<Head, Tail...>& t)
{
return /* details */;
}
```

The “details” of the definition of tail() are ugly and complicated. If the designers of tuple had meant for us to use tail() on a tuple, they would have provided it as a member.

Given tuple, we can make tuples and copy and manipulate them:

```
tuple<string,vector<double>> tt("hello",{1,2,3,4},1.2); string h = head(tt.head);
// "hello"
tuple<vector<int>,double> t2 = tail(tt.tail);
// {{1,2,3,4},1.2};
```

It can get tedious to mention all of those types. Instead, we can deduce them from argument types,

# Section 28.6.4

The Standard-Library tuple