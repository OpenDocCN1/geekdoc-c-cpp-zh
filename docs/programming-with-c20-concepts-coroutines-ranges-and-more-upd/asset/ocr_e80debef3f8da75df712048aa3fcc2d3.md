![](bbox=[0.12, 0.09, 0.85, 0.2])

Figure 1.4: The compiler evaluates possible constrained overloaded functions from the most to the least constrained.

```
19 private:
20     storage<T> value;
21     bool has_value(){};
22 };
```

# 1.12.4 Conditional methods

What we have seen so far for the copy operations and the destructor works for all methods, including special members like the default constructor, as long as we have a class template.

# 1.13 Concepts ordering

From time to time, we run into cases where we need to know which function or method the compiler selects, and the compiler needs to have a way of reaching that decision. We already have seen a case in the last listing. In the final solution, only one of the two destructors is constrained, the one which is active for a non-trivially destructible type. The defaulted destructor is unconstrained. So, how does the compiler decide which one to pick? The rule is that the lookup in the overload-set for a match starts with the most constrained function and walks its way down to the least constrained. A function with no constraint counts as least constrained as well. In the optional example, we could also have added a restriction to the defaulted destructor, requiring it to be active only for trivially destructible types. My advice is to abstain from that. Don't do inverted requires-clause s! Apply the least constraint principle.