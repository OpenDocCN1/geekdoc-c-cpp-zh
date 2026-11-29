
To have a set<Record>, we need to provide a comparison function. For example:

```
bool operator<(const Record& a, const Record& b)
{
    return a.label<b.label;
}
```

Given that, we can write:

```
set<Record> mr {{"duck",10}, {"pork",12}};
void read_test()
{
    for (auto& r : mr) {
        cout << "{ "<<r.label<<" : "<<r.value<<" }";
    }
    cout << endl;
}
```

The key of an element in an associative container is immutable (§iso.23.2.4). Therefore, we cannot change the values of a set. We cannot even change a member of an element that takes no part in the comparison. For example:

```
void modify_test()
{
    for (auto& r : mr) {
        // error: set elements are immutable
    }
}
```

If you need to modify an element, use a map. Don't try to modify a key: if you were to succeed, the underlying mechanism for finding elements would break.

## 31.4.3.2 Unordered Associative Containers

The unordered associative containers (unordered_map, unordered_set, unordered_multimap, unordered_multiset) are hash tables. For simple uses, there are few differences from (ordered) containers because the associative containers share most operations (§31.4.3.1). For example:

```
unordered_map<string,int> score1 {
    {"andy", 7}, {"al", 9}, {"bill", -3}, {"barbara", 12}
};
```

```
map<string,int> score2 {
    {"andy", 7}, {"al", 9}, {"bill", -3}, {"barbara", 12}
};
```

```
template<typename X, typename Y>
ostream& operator<<(ostream& os, pair<X,Y>& p)
{
    return os << "{ "<<p.first<<" : "<<p.second<<" }";
}
```

```
void user()
{
    cout <<"unordered: ";
    for (const auto& x : score1)
        cout << x << ", ";
    cout << "\nordered: ";
    for (const auto& x : score2)
        cout << x << ", ";
}
```

The visible difference is that iteration through a map is ordered and for an unordered_map it is not:

```
unordered: {andy,7}, {al,9}, {bill,-3}, {barbara,12},
ordered: {al,9}, {andy,7}, {barbara,12}, {bill,-3},
```

Iteration over an unordered_map depends on the order of insertion, the hash function, and the load factor. In particular, there is no guarantee that elements are printed in the order of their insertion.

## 31.4.3.3 Constructing unordered_maps

The unordered_map has a lot of template arguments and member type aliases to match:

```
template<typename Key,
    typename T,
    typename Hash = hash<Key>,
    typename Pred = std::equal_to<Key>,
    typename Allocator = std::allocator<std::pair<const Key, T>>>
class unordered_map {
public:
    using key_type = Key;
    using value_type = std::pair<const Key, T>;
    using mapped_type = T;
    using hasher = Hash;
    using key_equal = Pred;
    using allocator_type = Allocator;
    using pointer = typename allocator_traits<Allocator>::pointer;
    using const_pointer = typename allocator_traits<Allocator>::const_pointer;
    using reference = value_type&;
    using const_reference = const value_type&;
    using size_type = /* implementation-defined */;
    using difference_type = /* implementation-defined */;
    using iterator = /* implementation-defined */;
    using const_iterator = /* implementation-defined */;
    using local_iterator = /* implementation-defined */;
    using const_local_iterator = /* implementation-defined */;
    // ...
};
```

By default, an unordered_map<...> uses hash<...> for hashing and equal_to<...> to compare keys.

The default equal_to<X> (§33.4) simply compares X values using ==

The general (primary) template hash doesn't have a definition. It is up to users of a type X to define hash<X> if needed. For common types, such as string, standard hash specializations are provided, so the user need not provide them:

| Types with hash<T> (§iso.20.8.12) Supplied by the Standard Library |
|---|
| string | u16string | u32string | wstring |
| C-style string | bool | characters | integers |
| floating-point types | pointers | type_index | thread::id |
| error_code | bitset<N> | unique_ptr<T,D> | shared_ptr<T> |

A hash function (e.g., a specialization of hash for a type T or a pointer to function) must be callable with an argument of type T and return a size_t (§iso.17.6.3.4). Two calls of a hash function for the same value must give the same result, and ideally such results are uniformly distributed over the set of size_t values so as to minimize the chances that h(x)==h(y) if x!=y.

There is a potentially bewildering set of combinations of template argument types, constructors, and defaults for an unordered container. Fortunately, there is a pattern:

| unordered_map<K,T,H,E,A> Constructors (§iso.23.5.4) |
|---|
| unordered_map m (n,hf,eql,a); | Construct m with n buckets, the hash function hf, the equality function eql, and the allocator a; explicit |
| unordered_map m (n,hf,eql); | unordered_map m (n,hf,eql,allocator_type{}); explicit |
| unordered_map m (n,hf); | unordered_map m (n,hf,key_eq{}); explicit |
| unordered_map m (n); | unordered_map m (n,hasher{}); explicit |
| unordered_map m {}; | unordered_map m (N); the bucket count N is implementation-defined; explicit |

Here, n is an element count for an otherwise empty unordered_map.

| unordered_map<K,T,H,E,A> Constructors (§iso.23.5.4) |
|---|
| unordered_map m (b,e,hf,eql,a); | Construct m with n buckets from the elements of [b:e), using hash function hf, the equality function eql, and the allocator a; |
| unordered_map m (b,e,hf,eql); | unordered_map m (b,e,hf,eql,allocator_type{}); unordered_map m (b,e,hf,key_eq{}); |
| unordered_map m (b,e,hf); | unordered_map m (b,e,hasher{}); |
| unordered_map m (b,e,n); | unordered_map m (b,e,n); |
| unordered_map m (b,e); | the bucket count N is implementation-defined |

Here, we get the initial elements from a sequence [b:e). The number of elements will be the number of elements in [b:e), distance(b,e).

| unordered_map<K,T,H,E,A> Constructors (§iso.23.5.4) |
| :--- |
| unordered_map m (ielem),n,hf,eql,a); | Construct m from the elems of an initializer_list, using n buckets, the hash function hf, the equality function eql, and the allocator a |
| unordered_map m ((ielem),n,hf,eq); | unordered_map m ((ielem),n,hf,allocator_type()); |
| unordered_map m ((ielem),n,hf); | unordered_map m ((ielem),n,hf,key_equal()); |
| unordered_map m ((ielem),n); | unordered_map m ((ielem),n,hasher()); |
| unordered_map m ((ielem)); | unordered_map m ((ielem),N); |
| | the bucket count N is implementation-defined |

Here, we get the initial elements from a sequence from a q-delimited initializer list of elements. The number of elements in the unordered_map will be the number of elements in the initializer list.

Finally, unordered_map has copy and move constructors, and also equivalent constructors that supply allocators:

| unordered_map<K,T,H,E,A> Constructors (§iso.23.5.4) |
| :--- |
| unordered_map m (m2); | Copy and move constructors: construct m from m2 |
| unordered_map m (a); | Default construct m and give it allocator a: explicit |
| unordered_map m (m2,a); | Construct m from m2 and give it allocator a |

Be careful when constructing an unordered_map with one or two arguments. There are many possible combinations of types, and mistakes can lead to strange error messages. For example:

```
map<string,int> m (My_comparator); // OK
unordered_map<string,int> um (My_hasher); // error
```

A single constructor string must be another unordered_map (for a copy or move constructor), a bucket count, or an allocator. Try something like:

```
unordered_map<string,int> um (100,My_hasher); // OK
```

## 31.4.3.4 Hash and Equality Functions

Naturally, a user can define a hash function. In fact, there are several ways to do that. Different techniques serve different needs. Here, I present several versions, starting with the most explicit and ending with the simplest. Consider a simple Record type:

```
struct Record {
    string name;
    int val;
};
```

I can define Record hash and equality operations like this:

```
struct Nocase_hash {
    int d = 1; // shift code d number of bits in each iteration
```
