```
using Element_type = typename C::value_type;
template<typename Container>
void algo(Container& c)
{
    Vector<Element_type<Container>> vec; // keep results here
    // ...
}
```

The aliasing mechanism can be used to define a new template by binding some or all template arguments. For example:

```
template<typename Key, typename Value>
class Map {
    // ...
};
```

```
template<typename Value>
```

```
using String_map = Map<string, Value>;
```

```
String_map<int> m; // m is a Map<string,int>
```

ptg10564057

See §23.6.

# 3.5 Advice

+   [1]

Express ideas directly in code; §3.2.