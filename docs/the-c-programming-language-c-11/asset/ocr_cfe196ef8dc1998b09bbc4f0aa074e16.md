Given this hash function and equality function, we can define an unordered_set:

```
```cpp
unordered_set<Record,decltype(&hf),decltype(&eq)> m {
    {"andy",7}, {"al",9}, {"bill",-3}, {"barbara",12},
    hf,
    eq
};
```
```

```
```cpp
for (auto r : m)
    cout << "" << r.name << ',' << r.val << "\n";
}
```
```

I used decltype to avoid having to explicitly repeat the types of hf and eq.

If we don't have an initializer list handy, we can give an initial size instead:

```
```cpp
unordered_set<Record,decltype(&hf),decltype(&eq)> m (10,hf,eq);
```
```

That also makes it a bit easier to focus on the hash and equality operations.

If we wanted to avoid separating the definitions of hf and eq from their point of use, we could try lambdas:

```
```cpp
unordered_set<Record,
    function<size_t(const Record&)>,    // hash type
    function<bool(const Record&, const Record&)>    // equal type
> m { 10,
    [](const Record& r) { return hash<string>()(r.name)+hash<int>()(r.val); },
    [](const Record& r1, const Record& r2) { return r.name==r2.name && r.val==r2.val; }
};
```
```

The point about using (named or unnamed) lambdas instead of functions is that they can be defined locally in a function, next to their use.

However, here, function may incur overhead that I would prefer to avoid if the unordered_set was heavily used. Also, I consider that version messy and prefer to name the lambdas:

```
```cpp
auto fh = [](const Record& r) { return hash<string>()(r.name)+hash<int>()(r.val); };
auto eq = [](const Record& r1, const Record& r2) { return r1.name==r2.name && r1.val==r2.val; };
```
```

```
```cpp
unordered_set<Record, decltype(fh), decltype(eq)> m (10,fh,eq);
```
```

Finally, we may prefer to define the meaning of hash and equality once for all unordered containers of Record by specializing the standard-library hash and equal_to templates used by unordered_map:

```
```cpp
namespace std {
template<>
struct hash<Record>{
    size_t operator()(const Record &r) const
    { return hash<string>()(r.name)+hash<int>()(r.val); }
}
};
```
```