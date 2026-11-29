
## 31.4.3.1 Ordered Associative Containers

“Multi” sets or maps for which multiple entries can exist for each key

The name of an associate container indicates its place in this 3-dimensional space: {set|map, plain|unordered, plain|multi}. “Plain” is never spelled out, so the associative containers are: Associative Containers (§iso.23.4.1, §iso.23.5.1)

- set
- multiset
- unordered_set
- unordered_multiset
- map
- multimap
- unordered_map
- unordered_multimap

Their template arguments are described in §31.4.

Internally, a map and an unordered_map are very different. See §31.2.1 for graphical representations. In particular, map uses its comparison criterion (typically < ) on a key to search through a balanced tree (an O(log(n)) operation), whereas unordered_map applies a hash function on a key to find a slot in a hash table (an O(1) operation for a good hash function).

Here are the template arguments and member types for map:

```
template<typename Key,
typename T,
typename Compare = less<Key>,
typename Allocator = allocator<pair<const Key, T>>>
class map {
public:
```

910 STL Containers

Chapter 31

```
using key_type = Key;
```

```
using mapped_type = T;
```

```
using value_type = pair<const Key, T>;
```

```
using key_compare = Compare;
```

```
using allocator_type = Allocator;
```

```
using reference = value_type&;
```

```
using const_reference = const value_type&;
```

```
using iterator =/* implementation-defined */;
```

```
using const_iterator =/* implementation-defined */;
```

```
using size_type =/* implementation-defined */;
```

```
using difference_type =/* implementation-defined */;
```

```
using pointer = typename allocator_traits<Allocator>::pointer;
```

```
using const_pointer = typename allocator_traits<Allocator>::const_pointer;
using reverse_iterator = std::reverse_iterator<iterator>;
```

```
using const_reverse_iterator = std::reverse_iterator<const_iterator>;
```

```
class value_compare { /* operator()(k1,k2) does a key_compare()(k1,k2) */ };
```

```
// ...
```

```
};
```

In addition to the constructors mentioned in §31.3.2, the associative containers have constructors allowing a programmer to supply a comparator:

### map<K,T,C,A> Constructors (§iso.23.4.4.2)

- `map m {cmp,a};` Construct m to use comparator cmp and allocator a; explicit `map m {cmp};`
- `map m {cmp, A{}};` explicit
- `map m {};`
- `map m {{}};` explicit
- `map m {b,e,cmp,a};` Construct m to use comparator cmp and allocator a; initialize with the elements from [b,e)
- `map m {b,e,cmp};`
- `map m {b,e, cmp, A{}};`
- `map m {b,e};`
- `map m {b,e,C{}};`
- `map m {m2};`

### Copy and move constructors

- `map m {a};` Construct default map; use allocator a; explicit
- `map m {m2,a};` Copy or move construct m from m2; use allocator a
- `map m {{elem},cmp,a};` Construct m to use comparator cmp and allocator a; initialize with the elements from initializer_list {elem}
- `map m {{elem},cmp};`
- `map m {{elem},cmp,A{}};`
- `map m {{elem}};`
- `map m {{elem},C{}};`

For example:

```
map<string,pair<Coordinate,Coordinate>> locations
{
{"Copenhagen",{"55:40N","12:34E"}},
{"Rome",{"41:54N","12:30E"}},
{"New York",{"40:40N","73:56W"}}
};
```

The associative containers offer a variety of insertion and lookup operations: Associative Container Operations (§iso.23.4.4.1)

- `v=c[k]` v is a reference to the element with key k; if k is not found, `{k,mapped_type{}}` is inserted into c; only for map and unordered_map
- `v=c.at(k)` v is a reference to the element with key k; if k is not found, an out_of_range is thrown; only for map and unordered_map

### Section 31.4.3.1

### Ordered Associative Containers

### Associative Container Operations (continued) (§iso.23.4.4.1)

- `p=c.find(k)` p points to the first element with key k or c.end()
- `p=c.lower_bound(k)` p points to the first element with key >=k or c.end(); ordered containers only
- `p=c.upper_bound(k)` p points to the first element with key >k or c.end(); ordered containers only
- `pair(p1,p2)=c.equal_range(k)` p1=c.lower_bound(k); p2=c.upper_bound(k)
- `pair(p,b)=c.insert(x)` x is a value_type or something that can be copied into a value_type (e.g., a two-element tuple); b is true if x was inserted and false if there already was an entry with x's key; p points to the (possibly new) element with x's key
- `p2=c.insert(p,x)` x is a value_type or something that can be copied into a value_type (e.g., a two-element tuple); p is a hint of where to start looking for an element with x's key; p2 points to the (possibly new) element with x's key
- `c.insert(b,e)` c.insert t(*p) for every p in [b:e)
- `c.insert({args})` Insert each element of the initializer_list args; an element is of type pair<key_type,mapped_type>
- `p=c.emplace(args)` p points to an object of c's value_type constructed from args and inserted into c
- `p=c.emplace_hint(h,args)` p points to an object of c's value_type constructed from args and inserted into c; h is an iterator into c, possibly used as a hint of where to start to search for a place for the new entry
- `r=c.key_comp()` r is a copy of the key comparison object; ordered containers only
- `r=c.value_comp()` r is a copy of the value comparison object; ordered containers only
- `n=c.count(k)` n is the number of elements with key k

Operations specific to unordered containers are presented in §31.4.3.5.

If a key, k, is not found by a subscript operation, m[k], a default value is inserted. For example:

```
map<string,string> dictionary;
dictionary["sea"]="large body of water";
// insert t or assign to element
cout << dictionary["sea"];
// read value
```

If seal is not in the dictionary, nothing is printed: the empty string was entered as the value for seal and returned as the result of the lookup.

912 STL Containers

Chapter 31

If that is not the desired behavior, we can use find() and insert() directly:

```
auto q = dictionary.find("seal"); // lookup; don't insert if
(q==dictionary.end()) {
cout << "entry not found";
dictionary.insert(make_pair("seal","eats fish"));
}
else
cout << q->second;
```

In fact, [] is little more than a convenient notation for insert(). The result of m[k] is equivalent to the result of (*(m.insert(make_pair(k,V{})).first)).second, where V is the mapped type.

The insert(make_pair()) notation is rather verbose. Instead, we could use emplace(): dictionary.emplace("sea cow","extinct");

Depending on the quality of the optimizer, this may also be more efficient.

If you try to insert a value into a map and there already is an element with its key, the map is unchanged. If you want to have more than one value for a single key, use a multimap.

The first iterator of the pair (§34.2.4.1) returned by equal_range() is lower_bound() and the second upper_bound(). You can print the value of all elements with the key "apple" in a multimap<string,int> like this:

```
multimap<string,int> mm {{"apple",2}, {'pear',2}, {"apple",7},
{"orange",2}, {"apple",9}};
const string k {"apple"};
auto pp = mm.equal_range(k);
if (pp.first==pp.second)
cout << "no element with value " << k << "\n";
else {
cout << "elements with value " << k << ":\n";
for (auto p=pp.first; p!=pp.second; ++p)
cout << p->second << ' ';
}
```

This prints 2 7 9.

I could equivalently have written:

```
auto pp = make_pair(m.lower_bound(),m.upper_bound());
// ...
```

However, that would imply an extra traversal of the map. The equal_range(), lower_bound(), and upper_bound() are also provided for sorted sequences (§32.6).

I tend to think of a set as a map with no separate value_type. For a set, the value_type is also the key_type. Consider:

```
struct Record {
string label;
int value;
};
```

Section 31.4.3.1

Ordered Associative Containers

913

To have a set<Record>, we need to provide a comparison function. For example: bool operator<(const Record& a, const Record& b)

```
{
return a.label<b.label;
}
```

Given that, we can write:

```
set<Record> mr {{"duck",10},{"pork",12}};
```

```
void read_test()
```
