
![](img/c86dde5803a22b036ed54d757bc4f205_530_0.png)

## Construction, Destruction, and Assignment

| Member Name | Description |
| --- | --- |
| constructor | constructs new `shared_ptr` |
| destructor | destroys managed object if no other references to it remain |
| operator= | assign `shared_ptr` |

## Modifiers

| Member Name | Description |
| --- | --- |
| reset | replaces managed object |
| swap | swaps managed objects |

## Observers

| Member Name | Description |
| --- | --- |
| `get` | returns pointer to managed object |
| `use_count` | returns number of `shared_ptr` objects referring to same managed object |
| `unique` | checks if managed object is managed only by current `shared_ptr` instance |
| `operator bool` | checks if there is associated managed object |
| `owner_before` | provide owner-based ordering of shared pointers |

## Dereferencing/Subscripting

| Member Name | Description |
| --- | --- |
| `operator*` | dereference pointer to managed object |
| `operator->` | dereference pointer to managed object |
| `operator[]` | provide indexed access to managed array |

```cpp
#include <memory>
#include <cassert>

int main() {
    auto p1(std::make_shared<int>(0));
    assert(*p1 == 0 && p1.use_count() == 1 && p1.unique());

    std::shared_ptr<int> p2(p1);
    assert(*p2 == 0 && p2.use_count() == 2 && !p2.unique());

    *p2 = 42;
    assert(*p1 == 42);

    p2.reset();
    assert(!p2);
    assert(*p1 == 42 && p1.use_count() == 1 && p1.unique());

    int* ip = p1.get();
    assert(*ip == 42);

    ip = p2.get();
    assert(ip == nullptr);
}
```

```cpp
#include <memory>
#include <iostream>
#include <string>

int main() {
    std::shared_ptr<std::string> s =
        std::make_shared<std::string>("hello");

    std::shared_ptr<const std::string> cs = s;

    *s = "goodbye";

    // *cs = "bonjour"; // ERROR: const

    std::cout << *cs.get() << '\n';
}
```

```cpp
#include <memory>
#include <vector>
#include <cassert>
#include <iostream>

struct Widget {
    Widget(int i_, const std::vector<int>& v_) :
        i(i_), v(v_) {}
    ~Widget() {std::cout << "destructor called\n";}
    int i;
    std::vector<int> v;
};

int main() {
    auto wp(std::make_shared<Widget>(42,
        std::vector<int>{1, 2, 3}));
    assert(wp.use_count() == 1);
    assert(wp->i == 42 && wp->v.size() == 3);
    std::shared_ptr<std::vector<int>> vp(wp, &wp->v);
    assert(wp.use_count() == 2 && vp.use_count() == 2);
    assert(vp->size() == 3);
    wp = nullptr; // equivalently: wp.reset();
    // managed Widget object not destroyed
    assert(vp.use_count() == 1 && vp->size() == 3);
    vp = nullptr; // equivalently: vp.reset();
    // managed Widget object destroyed
    // ...
}
```

```
1 #include <memory>
2 #include <array>
3 #include <string>
4 #include <iostream>
5 
6 using namespace std::literals;
7 
8 int main() {
9     std::array<std::shared_ptr<const std::string>, 3> all = {
10         std::make_shared<const std::string>("apple"s),
11         std::make_shared<const std::string>("orange"s),
12         std::make_shared<const std::string>("banana"s)
13     };
14     std::array<std::shared_ptr<const std::string>, 2> some = {
15     {all[0], all[1]};
16 
17     for (auto& x : all) {
18         std::cout << *x << ' ' << x.use_count() << '\n';
19     }
20 }
21 
22 /* output:
23 apple 2
24 orange 2
25 banana 1
26 */
```

![](img/c86dde5803a22b036ed54d757bc4f205_537_0.png)

## Section 3.1.4

### The `std::weak_ptr` Class Template

- reference counting nature of `std::shared_ptr` causes it to leak memory in case of circular references
- such cycles should be broken with `std::weak_ptr` (to be discussed shortly)

```cpp
#include <memory>
#include <iostream>
#include <cassert>

struct Node {
    Node(int id_) : id(id_) {}
    ~Node() {std::cout << "destroying node " << id << '\n';}
    std::shared_ptr<Node> parent;
    std::shared_ptr<Node> left;
    std::shared_ptr<Node> right;
    int id;
};

void func() {
    std::shared_ptr<Node> root(std::make_shared<Node>(1));
    assert(root.use_count() == 1);
    root->left = std::make_shared<Node>(2);
    assert(root.use_count() == 1 &&
           root->left.use_count() == 1);
    root->left->parent = root;
    assert(root.use_count() == 2 &&
           root->left.use_count() == 1);
    // When root is destroyed, the reference count for each
    // of the managed Node objects does not reach zero, and
    // no Node object is destroyed.
    // Node::~Node is not called here
}
```

- `std::weak_ptr` is *smart pointer* that holds *non-owning* (i.e., “weak”) reference to object managed by `std::shared_ptr`
- `weak_ptr` must be converted to `std::shared_ptr` in order to access referenced object
- declaration: `template <class T> class weak_ptr;`
- `T` is type of referenced object
- `weak_ptr` object is *movable* and *copyable*
- `std::weak_ptr` is used to break circular references with `std::shared_ptr`

## Construction, Destruction, and Assignment

| Member Name | Description |
| --- | --- |
| `constructor` | constructs new `weak_ptr` |
| `destructor` | destroys `weak_ptr` |
| `operator=` | assign `weak_ptr` |

## Modifiers

| Member Name | Description |
| --- | --- |
| `reset` | replaces managed object |
| `swap` | swaps managed objects |

## Observers

| Member Name | Description |
| --- | --- |
| `use_count` | returns number of `shared_ptr` objects referring to same managed object |
| `expired` | checks if referenced object was already deleted |
| `lock` | creates `shared_ptr` that manages referenced object |
| `owner_before` | provide owner-based ordering of weak pointers |

shared_ptr<T> or weak_ptr<T>

![](img/c86dde5803a22b036ed54d757bc4f205_544_0.png)

- each `shared_ptr<T>` and `weak_ptr<T>` object contains:
  - pointer to object of type `T` (i.e., managed object or subobject thereof)
  - pointer to control block
- control block contains:
  - pointer to managed object (for deletion)
  - use count: number of `shared_ptr` instances pointing to object
  - weak count: number of `weak_ptr` instances pointing to object, plus one if use count is nonzero
  - other data (i.e., deleter and allocator)
- managed object is deleted when use count reaches zero
- control block is deleted when weak count reaches zero (which implies use count is also zero)

```cpp
#include <memory>
#include <iostream>
#include <cassert>

void func(std::weak_ptr<int> wp) {
    auto sp = wp.lock();
    if (sp) {
        std::cout << *sp << '\n';
    } else {
        std::cout << "expired\n";
    }
}

int main() {
    std::weak_ptr<int> wp;
    {
        auto sp = std::make_shared<int>(42);
        wp = sp;
        assert(wp.use_count() == 1 && wp.expired() == false);
        func(wp);
        // When sp destroyed, wp becomes expired.
    }
    assert(wp.use_count() == 0 && wp.expired() == true);
    func(wp);
}
```

```cpp
#include <memory>
#include <iostream>
#include <cassert>

struct Node {
    Node(int id_) : id(id_) {}
    ~Node() {std::cout << "destroying node " << id << '\n';}
    std::weak_ptr<Node> parent;
    std::shared_ptr<Node> left;
    std::shared_ptr<Node> right;
    int id;
};

void func() {
    std::shared_ptr<Node> root (std::make_shared<Node>(1));
    assert(root.use_count() == 1);
    root->left = std::make_shared<Node>(2);
    assert(root.use_count() == 1 &&
           root->left.use_count() == 1);
    root->left->parent = root;
    assert(root.use_count() == 1 &&
           root->left.use_count() == 1);
    // The reference count for each of the managed Node
    // objects reaches zero, and these objects are
    // destroyed.
    // Node::~Node is called twice here
}
```

## Section 3.1.5

### The boost::intrusive_ptr Class Template

- boost::intrusive_ptr provides intrusive shared pointer type
- aside from being intrusive, similar to boost::shared_ptr (which is similar to std::shared_ptr)
- declaration: `template <class T> class intrusive_ptr;`
- `T` is type of referenced object
- new reference is added by calling function (provided by user) with signature: `void intrusive_ptr_add_ref (T*)`
- reference is eliminated by calling function (provided by user) with signature: `void intrusive_ptr_release (T*)`
- `intrusive_ptr_release` responsible for destroying underlying object when reference count reaches zero
