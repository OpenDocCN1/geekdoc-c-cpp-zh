
| shared_ptr<T> Helpers (continued) (§iso.20.7.2.2.6, §iso.20.7.2.2.7) |
| --- |
| sp==sp2 | sp.cp==sp2.cp; sp or sp2 may be the nullptr |
| sp<=sp2 | less<T>()<sp.cp,sp2.cp; sp or sp2 may be the nullptr |
| sp!=sp2 | !(sp==sp2) |
| sp>=sp2 | sp2<=sp |
| sp>sp2 | !(sp<=sp2) |
| sp<sp2 | !(sp>=sp2) |
| swap(sp,sp2) | sp.swap(sp2) |
| sp2=static_pointer_cast(sp) | static_cast for shared pointers: |
| | sp2=shared_ptr<T>(static_cast<T*>(sp.cp)); noexcept |
| sp2=dynamic_pointer_cast(sp) | dynamic_cast for shared pointers: |
| | sp2=shared_ptr<T>(dynamic_cast<T*>(sp.cp)); noexcept |
| sp2=const_pointer_cast(sp) | const_cast for shared pointers: |
| | sp2=shared_ptr<T>(const_cast<T*>(sp.cp)); noexcept |
| dp=get_deleter<D>(sp) | If sp has a deleter of type D, *dp is sp's deleter; |
| | otherwise, dp=nullptr; noexcept |
| os<<sp | Write sp to ostream os |

For example:

```
struct S {
    int i;
    string s;
    double d;
    ...
};
```

```
auto p = make_shared<S>(1,"Ankh Morpork",4.65);
```

Now, p is a shared_ptr<S> pointing to an object of type S allocated on the free store, containing {1,"Ankh Morpork",4.65}.

Note that unlike unique_ptr::get_deleter(), shared_ptr's deleter is not a member function.

## 34.3.3 weak_ptr

A weak_ptr refers to an object managed by a shared_ptr. To access the object, a weak_ptr can be converted to a shared_ptr using the member function lock(). A weak_ptr allows access to an object, owned by someone else, that

- You need access to (only) if it exists
- May get deleted (by someone else) at any time
- Must have its destructor called after its last use (usually to delete a non-memory resource)

In particular, we use weak pointers to break loops in data structures managed using shared_ptrs.

Think of a weak_ptr as a structure with two pointers: one to the (potentially shared) object and one to the use count structure of that object's shared_ptrs:

![](img/998771956065977f4779cce408a47b13_1008_0.png)

The “weak use count” is needed to keep the use count structure alive because there may be weak_ptrs after the last shared_ptr for an object (and the object) is destroyed.

```
template<typename T>
class weak_ptr {
public:
    using element_type = T;
    // ...
};
```

A weak_ptr has to be converted to a shared_ptr to access “its” object, so it provides relatively few operations:

| weak_ptr<T> => ([iso.20.7.2.3]) |
|---|
| cp is the contained pointer; wuc is the weak use count |
| weak_ptr wp (); | Default constructor: cp=nullptr; constexpr; noexcept |
| weak_ptr wp (pp); | Copy constructor: cp=pp.pp; ++wuc; |
| wp.~weak_ptr() | Destructor: no effect on cp; --wuc |
| wp=pp | Copy: decrease wuc and set wp to pp; weak_ptr(pp).swap(wp); |
| | pp is a weak_ptr or a shared_ptr; noexcept |
| wp.swap(wp2) | Exchange wp's and wp2's values; noexcept |
| wp.reset() | Decrease wuc and set wp to nullptr; |
| | weak_ptr<T>::swap(wp2); noexcept |
| n=wp.use_count() | n is the number of shared_ptrs to cp; noexcept |
| wp.expired() | Are there any shared_ptrs to cp? noexcept |
| sp=wp.lock() | Make a new shared_ptr for cp; noexcept |
| x=wp.owner_before(pp) | x is an ordering function (strict weak order; §31.2.2.1); |
| | pp is a shared_ptr or a weak_ptr |
| swap(wp, wp2) | wp.swap(wp2); noexcept |

Consider an implementation of the old “asteroid game.” All asteroids are owned by “the game,” but each asteroid must keep track of neighboring asteroids and handle collisions. A collision typically leads to the destruction of one or more asteroids. Each asteroid must keep a list of other asteroids in its neighborhood. Note that being on such a neighbor list should not keep an asteroid “alive” (so a shared_ptr would be inappropriate). On the other hand, an asteroid must not be destroyed while another asteroid is looking at it (e.g., to calculate the effect of a collision). And obviously, an asteroid destructor must be called to release resources (such as a connection to the graphics system). What we need is a list of asteroids that might still be intact and a way of “grabbing onto one” for a while. A weak_ptr does just that:

```
void owner()
{
    // ...
    vector<shared_ptr<Asteroid>> va(100);
    for (int i=0; i<va.size(); ++i) {
        // ... calculate neighbors for new asteroid ...
        va[i].reset(new Asteroid(weak_ptr<Asteroid>(va[neighbor])));
        launch();
    }
    // ...
}
```

Obviously, I radically simplified “the owner” and gave each new Asteroid just one neighbor. The key is that we give the Asteroid a weak_ptr to that neighbor. The owner keeps a shared_ptr to represent the ownership that’s shared whenever an Asteroid is looking (but not otherwise). The collision calculation for an Asteroid will look something like this:

```
void collision(weak_ptr<Asteroid>& p)
{
    if (auto q = p.lock()) { // p.lock returns a shared_ptr to p’s object
        // ... that Asteroid still exists: calculate ...
    } else { // Oops: that Asteroid has already been destroyed
        p.reset();
    }
}
```

Note that even if a user decides to shut down the game and deletes all Asteroids (by destroying the shared_ptrs representing ownership), every Asteroid that is in the middle of calculating a collision still finishes correctly: after the p.lock(), it holds a shared_ptr that will not become invalid.

## 34.4 Allocators

The STL containers (§31.4) and string (Chapter 36) are resource handles that acquire and release memory to hold their elements. To do so, they use allocators. The basic purpose of an allocator is to provide a source of memory for a given type and a place to return that memory to once it is no longer needed. Thus, the basic allocator functions are:

- p=a.allocate(n); // acquire space for n objects of type T
- a.deallocate(p,n); // release space for n objects of type T pointed to by p

For example:

```
template<typename T>
struct Simple_alloc {
    using value_type = T;    // use new[] and delete[] to allocate and deallocate bytes
    Simple_alloc() {}
    T* allocate(size_t n)
    {
        return reinterpret_cast<T*>(new char[n*sizeof(T)]);
    }
    void deallocate(T* p, size_t n)
    {
        delete[] reinterpret_cast<char*>(p);
    }
    // ...
};
```

Simple_alloc happens to be the simplest standards-conforming allocator. Note the casts to and from char*: allocate() does not invoke constructors and deallocate() does not invoke destructors; they deal in memory, not typed objects.

I can build my own allocator to allocate from an arbitrary area of memory:

```
class Arena {
    void* p;
    int s;
    public:
    Arena(void* pp, int ss); // allocate from p[0..ss-1]
};
```

```
template<typename T>
struct My_alloc : Arena {
    using value_type = T;
    My_alloc(Arena& aa) : a(aa) {}
    My_alloc() {    // usual allocator stuff
    }
};
```

Once arenas are made, objects can be constructed in the memory allocated:

```
constexpr int sz{100000};
Arena my_arena1{new char[sz],sz};
Arena my_arena2{new char[10*sz],10*sz};
vector<int> v0;// allocate using default allocator
vector<int,My_alloc<int>> v1 {My_alloc<int>{my_arena1}}; // construct in my_arena1
vector<int,My_alloc<int>> v2 {My_alloc<int>{my_arena2}}; // construct in my_arena2
vector<int,Simple_alloc<int>> v3;    // construct on free store
```

Typically, the verbosity would be alleviated by the use of aliases. For example:

```
template<typename T>
using Arena_vec = std::vector<T, My_alloc<T>>;
template<typename T>
using Simple_vec = std::vector<T, Simple_alloc<T>>;
using Simple_vec = std::vector<T, Simple_alloc<T>>;

My_alloc<int> Alloc2 (my_arena2); // named allocator object

Arena_vec<complex<double>> vcd ({11.2}, {3.4}), Alloc2); // explicit allocator
Simple_vec<string> vs ("Sam Vimes", "Fred Colon", "Nobby Nobbs"); // default allocator
```

An allocator imposes scope overhead in a container only if its objects actually have state (like My_alloc). This is usually achieved by relying on the empty-base optimization (§28.5).

### 34.4.1 The Default Allocator

A default allocator that allocates using new and deallocates using delete is used (by default) by all standard-library containers.

```
template<typename T>
class allocator {
public:
    using size_type = size_t;
    using difference_type = ptrdiff_t;
    using pointer = T*;
    using const_pointer = const T*;
    using reference = T&;
    using const_reference = const T&;
    using value_type = T;

template<typename U>
struct rebind { using other = allocator<U>; };

allocator() noexcept;
allocator(const allocator&) noexcept;
template<typename U>
allocator(const allocator<U>&) noexcept;
~allocator();

pointer address(reference x) const noexcept;
const_pointer address(const_reference x) const noexcept;

pointer allocate(size_type n, allocator<void>::const_pointer hint = 0); // allocate n bytes
void deallocate(pointer p, size_type n); // deallocate n bytes

size_type max_size() const noexcept;

template<typename U, typename... Args>
void construct(U* p, Args&&... args); // new(p) U(args)
```
