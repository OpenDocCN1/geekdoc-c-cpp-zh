

using Tup = tuple<string,int>;
Tup t1 ("Columbia",11); // U.S. News 2012
Tup t2 ("Cambridge",2);

```
pair<Tup, Tup> p1 (t1,t2); // pair of tuples
pair<Univ,Univ> p2 (piecewise_construct,t1,t2); // pair of Univs
```

也就是说，p1.second 是 t2，即 ("Cambridge",2)。相比之下，p2.second 是 Univ{2}，即 ("Cambridge",2,"unknown")。

| p==p2 | p.first==p2.first && p.second==p2.second |
| --- | --- |
| p<p2 | p.first<p2.first || (!(p2.first<p.first) && p.second<p2.second) |
| p<=p2 | !(p2<p) |
| p>p2 | p2<p |
| p>=p2 | !(p2<p) |
| p!=p2 | !(p==p2) |
| swap(p,p2) | p.swap(p2) |
| p=make_pair(x,y) | p is a pair<decaytype(x),decaytype(y)> holding the value x,y; if possible, move rather than copy x and y |

The make_pair function avoids explicit mention of the element types of a pair. For example:

```
auto p = make_pair("Harvard",1736);
```

### 34.2.4.2 tuple

In <tuple>, the standard library provides class tuple and various supporting facilities. A tuple is a sequence of N elements of arbitrary types:

```
template<typename... Types>
class tuple {
public:
	// ...
};
```

The number of elements is zero or positive.

For details of tuple design, implementation, and use, see §28.5 and §28.6.4.

| tuple t (); | Default constructor: the empty tuple; constexpr |
| --- | --- |
| tuple t (args); | t has one element for each element of args; explicit |
| tuple t (t2); | Construct from tuple t2 |
| tuple t (p); | Construct from pair p |

| tuple<Types>... Members (continued) (§iso.20.4.2) |
|---|
| tuple t (allocator_arg, ta, args); | Construct from args using the allocator a |
| tuple t (allocator_arg, ta1, a2); | Construct from tuple t2 using the allocator a |
| tuple t (allocator_arg, ta, p); | Construct from pair p, using the allocator a |
| ~tuple() | Destructor: destroy each element |
| t=t2 | Copy assignment of tuples |
| t=move(t2) | Move assignment of tuples |
| t=p | Copy assignment of pair p |
| t=move(p) | Move assignment of pair p |
| t.swap(t2) | Exchange the values of tuples t and t2; noexcept |

The types of tuple and operands of = and arguments to swap(), etc., are not required to be the same. An operation is valid if (and only if) the implied operations on elements are valid. For example, we can assign one tuple to another if each element of the assigned tuple can be assigned to the target element. For example:

```
tuple<string, vector<double>, int> t2 = make_tuple("Hello, tuples!", vector<int>{1,2,3}, x);
```

An operation is noexcept if all the element operations are, and an operation throws only if a member operation throws. Similarly, a tuple operation is constexpr if the element operations are.

The number of elements in each tuple of a pair of operands (or arguments) must be the same. Note that the general tuple constructor is explicit. In particular, this does not work:

```
tuple<int,int,int> rotate(tuple<int,int,int> t) {
 return (t.get<2>(), t.get<0>(), t.get<1>()); // error: explicit tuple constructor
}
```

```
auto t2 = rotate((3,7,9)); // error: explicit tuple constructor
```

If all you need is two elements, you can use pair:

```
pair<int,int> rotate(pair<int,int> p) {
 return (p.second, p.first);
}
```

```
auto p2 = rotate((3,7));
```

For more examples, see §28.6.4.

| tuple<Types>... Helpers (§iso.20.4.2.4, §iso.20.4.2.9) (continues) |
|---|
| t=make_tuple(args) | Make tuple from args |
| t=forward_as_tuple(args) | t is a tuple of rvalue references to the elements in args so you can forward the elements of arg through t |
| t=tie(args) | t is a tuple of lvalue references to the elements of args so you can assign to the elements of args through t |

| Expression | Description |
|---|---|
| t=tuple_cat(args) | Concatenate tuples: args is one or more tuples; t has the members of the tuples in args in order |
| tuple_size<T>::value | The number of elements of the tuple T |
| tuple_element<I,T>::type | The type of the Nth element of the tuple T |
| get<N>(t) | A reference to the Nth element of the tuple t |
| t1==t2 | Are all elements of t1 and t2 equal? |
| | t1 and t2 must have the same number of elements |
| t1=t2 | t1==t2 |
| t1<t2 | Does t1 lexicographically compare less than t2? |
| t1>t2 | t2<t1 |
| t1<=t2 | !(t2<t1) |
| t1>=t2 | !(t2<t1) |
| uses_allocator<T,A>::value | Can a tuple<T> be allocated by an allocator of type A? |
| swap(t1,t2) | t1.swap(t2) |

For example, tie() can be used to extract elements from a tuple:

```
auto t = make_tuple(2,71828,299792458,"Hannibal");
double c;
string name;
tie(c,ignore,name) = t; // c==299792458; name=="Hannibal"
```

The name ignore refers to an object of a type that ignores assignments. Thus, an ignore in a tie() implies that attempts to assign to its tuple position are ignored. An alternative would be:

```
double c = get<double>(t); // c==299792458
string name = get<2>(t); // name=="Hannibal"
```

Obviously, this would be more interesting if the tuple came from “elsewhere” so that we didn’t trivially know the element values. For example:

```
tuple<int,double,string> compute();
// ...
double c;
string name;
tie(c,ignore,name) = t; // results in c and name
```

## 34.3 Resource Management Pointers

A pointer points to an object (or not). However, a pointer does not indicate who (if anyone) owns the objects. That is, looking just at a pointer, we have no idea who is supposed to delete the object pointed to, or how, or if at all. In <memory>, we find “smart pointers” to express ownership:

- unique_ptr (§34.3.1) to represent exclusive ownership
- shared_ptr (§34.3.2) to represent shared ownership
- weak_ptr (§34.3.2) to break loops in circular shared data structures

These resource handles are introduced in §5.2.1.

### 34.3.1 unique_ptr

The unique_ptr (defined in <memory>) provides a semantics of strict ownership:

- A unique_ptr owns the object to which it holds a pointer. That is, it is the unique_ptr’s obligation to destroy the object pointed to (if any) by its contained pointer.
- A unique_ptr cannot be copied (has no copy constructor or copy assignment). However, it can be moved.
- A unique_ptr stores a pointer and deletes the object pointed to (if any) using the associated deleter (if any) when it is itself destroyed (such as when a thread of control leaves the unique_ptr’s scope; §17.2.2).

The uses of unique_ptr include:

- Providing exception safety for dynamically allocated memory (§5.2.1, §13.3)
- Passing ownership of dynamically allocated memory to a function
- Returning dynamically allocated memory from a function
- Storing pointers in containers

Think of unique_ptr as being represented by a simple pointer (“the contained pointer”) or (if it has a deleter) as a pair of pointers:

![](img/998771956065977f4779cce408a47b13_1001_0.png)

When a unique_ptr is destroyed, its deleter is called to destroy the owned object. The deleter represents what it means to destroy an object. For example:

- A deleter for a local variable should do nothing.
- A deleter for a memory pool should return the object to the memory pool and destroy it or not, depending on how that pool is defined.
- The default (“no deleter”) version of unique_ptr uses delete. It doesn’t even store the default deleter. It can be a specialization or rely on the empty-base optimization (§28.5).

This way unique_ptr supports general resource management (§5.2).

```
template<typename T, typename D = default_delete<T>>
class unique_ptr {
public:
    using pointer = ptr;   // The type of the contained pointer;
                           // if ptr is D::pointer if that is defined, otherwise T*
    using element_type = T;
    using deleter_type = D;
    // ...
};
```

The contained pointer is not directly accessible to users.

| unique_ptr<T,D> (iso.20.7.1.2) | cp is the contained pointer. |
|---|---|
| `unique_ptr up {}` | Default constructor: `cp=nullptr`; constexpr; noexcept |
| `unique_ptr up (p)` | `cp=p`; use the default deleter; explicit; noexcept |
| `unique_ptr up (p,d)` | `cp=p`; `del` is the deleter; noexcept |
| `unique_ptr up (up2)` | Move constructor: `cp=up2.p`; `up2.p=nullptr`; noexcept |
| ~unique_ptr() | Destructor: if `cp!=nullptr` invoke `cp` deleter |
| `up=up2` | Move assignment: `reset(up2.cp)`; `up2.cp=nullptr`; noexcept |
| `up=nullptr` | `up.reset(nullptr)`; that is, delete `up`'s old object, if any |
| `bool b (up);` | Conversion to `bool`: `up.cp!=nullptr`; explicit |
| `x=up` | `x=up.cp`; for contained non-arrays only |
| `x=up->m` | `x=up.cp->m`; for contained non-arrays only |
| `x=up[n]` | `x=up.cp[n]`; for contained arrays only |
| `x=*get()` | `x=*cp` |
| `del=up.get_deleter()` | `del` is `up`'s deleter |
| `p=up.release()` | `p=up.cp`; `up.cp=nullptr` |
| `up.reset(p)` | If `up.cp!=nullptr` call deleter for `up.cp`; `up.cp=p` |
| `up.reset()` | `up.cp=nullptr`; call the deleter for the old value of `up.cp` |
| `up.swap(up2)` | Exchange `up` and `up2`'s values; noexcept |
| `up==up2` | `up.cp==up2.cp` |
| `up!=up2` | `up.cp!=up2.cp` |
| `up<up2` | `!(up>=up2)` |
| `up<=up2` | `!(up>up2)` |
| `up>=up2` | `!(up<up2)` |
| `up>up2` | `!(up<=up2)` |
| `swap(up,up2)` | `up.swap(up2)` |

Note: `unique_ptr` does not offer a copy constructor or copy assignment. Had it done so, the meaning of "ownership" would have been very hard to define and/or use. If you feel the need for copies, consider using a `shared_ptr` (§34.3.2).

It is possible to have a `unique_ptr` for a built-in array. For example:

```cpp
unique_ptr<int[]> make_sequence(int n)
{
    unique_ptr<int[]> p(new int[n]);
    for (int i=0; i<n; ++i)
        p[i]=i;
    return p;
}
```

This is provided as a specialization:

