```
template<typename T>
class Vector {
public:
    using value_type = T;
    // ...
};
```

In fact, every standard-library container provides `value_type` as the name of its value type (§31.3.1).
This allows us to write code that will work for every container that follows this convention. For
example:

```
template<typename C>
using Element_type = typename C::value_type;

template<typename Container>
void algo(Container& c)
{
    Vector<Element_type<Container>> vec; // keep results here
    // ...
}
```

The aliasing mechanism can be used to define a new template by binding some or all template argu-
ments. For example:

```
template<typename Key, typename Value>
class Map {
    // ...
};
```

```
template<typename Value>
using String_Map = Map<string, Value>;

String_Map<int> m; // m is a Map<string,int>
```

See §23.6.

# 3.5 Advice

+   [1] Express ideas directly in code; §3.2.
+   [2] Define classes to represent application concepts directly in code; §3.2.
+   [3] Use concrete classes to represent simple concepts and performance-critical components;
+   §3.2.1.
+   [4] Avoid “naked” new and delete operations; §3.2.1.2.
+   [5] Use resource handles and RAII to manage resources; §3.2.1.2.
+   [6] Use abstract classes as interfaces when complete separation of interface and implementation
+   is needed; §3.2.2.
+   [7] Use class hierarchies to represent concepts with inherent hierarchical structure; §3.2.4.