```
using type = T;
};
```

```
template<unsigned N, typename... Cases>
using Select = typename select<N,Cases...>::type;
```

# 28.3.2 Iteration and Recursion

The basic techniques for calculating a value at compile time can be illustrated by a factorial function template: