associative containers share most operations (§31.4.3.1). For example:

```
unordered_map<string,int> score1 {
    {"andy", 7}, {"al",9}, {"bill",-3}, {"barbara",12}
};
```

```
map<string,int> score2 {
    {"andy", 7}, {"al",9}, {"bill",-3}, {"barbara",12}
};
```

```
template<typename X, typename Y>
ostream& operator<<(ostream& os, pair<X,Y>& p)
{
    return os << '{' << p.first << ',' << p.second << '}';
}
```

# 914 STL Containers

# Chapter 31

```
void user()
{
    cout <<"unordered: ";
    for (const auto& x : score1)
    cout << x << ", ";
    cout << "\nordered: ";
    for (const auto& x : score2)
```