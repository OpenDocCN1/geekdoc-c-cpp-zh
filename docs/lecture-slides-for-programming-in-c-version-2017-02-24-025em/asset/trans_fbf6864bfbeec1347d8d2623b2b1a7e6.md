

![](img/c86dde5803a22b036ed54d757bc4f205_530_0.png)

## 构造、析构和赋值

| 成员名称 | 描述 |
| --- | --- |
| constructor | 构造新的 `shared_ptr` |
| destructor | 如果没有其他引用指向该对象，则销毁被管理的对象 |
| operator= | 赋值 `shared_ptr` |

## 修改器

| 成员名称 | 描述 |
| --- | --- |
| reset | 替换被管理的对象 |
| swap | 交换被管理的对象 |

## 观察者

| 成员名称 | 描述 |
| --- | --- |
| `get` | 返回指向被管理对象的指针 |
| `use_count` | 返回引用同一被管理对象的 `shared_ptr` 对象数量 |
| `unique` | 检查被管理对象是否仅由当前 `shared_ptr` 实例管理 |
| `operator bool` | 检查是否存在关联的被管理对象 |
| `owner_before` | 提供基于所有者的共享指针排序 |

## 解引用/下标访问

| 成员名称 | 描述 |
| --- | --- |
| `operator*` | 解引用指向被管理对象的指针 |
| `operator->` | 解引用指向被管理对象的指针 |
| `operator[]` | 提供对被管理数组的索引访问 |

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

## 第 3.1.4 节

### `std::weak_ptr` 类模板

- `std::shared_ptr` 的引用计数特性会导致在循环引用时发生内存泄漏
- 此类循环应使用 `std::weak_ptr` 打破（稍后讨论）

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

- `std::weak_ptr` 是 *智能指针*，它持有对由 `std::shared_ptr` 管理的对象的 *非拥有*（即“弱”）引用
- `weak_ptr` 必须转换为 `std::shared_ptr` 才能访问被引用的对象
- 声明：`template <class T> class weak_ptr;`
- `T` 是被引用对象的类型
- `weak_ptr` 对象是 *可移动* 和 *可复制* 的
- `std::weak_ptr` 用于打破与 `std::shared_ptr` 的循环引用

## 构造、析构和赋值

| 成员名称 | 描述 |
| --- | --- |
| `constructor` | 构造新的 `weak_ptr` |
| `destructor` | 销毁 `weak_ptr` |
| `operator=` | 赋值 `weak_ptr` |

## 修改器

| 成员名称 | 描述 |
| --- | --- |
| `reset` | 替换被管理的对象 |
| `swap` | 交换被管理的对象 |

## 观察者

| 成员名称 | 描述 |
| --- | --- |
| `use_count` | 返回引用同一被管理对象的 `shared_ptr` 对象数量 |
| `expired` | 检查被引用对象是否已被删除 |
| `lock` | 创建管理被引用对象的 `shared_ptr` |
| `owner_before` | 提供基于所有者的弱指针排序 |

`shared_ptr<T>` 或 `weak_ptr<T>`

![](img/c86dde5803a22b036ed54d757bc4f205_544_0.png)

- 每个 `shared_ptr<T>` 和 `weak_ptr<T>` 对象包含：
  - 指向类型 `T` 对象的指针（即被管理对象或其子对象）
  - 指向控制块的指针
- 控制块包含：
  - 指向被管理对象的指针（用于删除）
  - 使用计数：指向该对象的 `shared_ptr` 实例数量
  - 弱计数：指向该对象的 `weak_ptr` 实例数量，如果使用计数非零则加一
  - 其他数据（即删除器和分配器）
- 当使用计数达到零时，被管理对象被删除
- 当弱计数达到零时，控制块被删除（这意味着使用计数也为零）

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

## 第 3.1.5 节

### `boost::intrusive_ptr` 类模板

- `boost::intrusive_ptr` 提供侵入式共享指针类型
- 除了是侵入式之外，与 boost::shared_ptr 相似（而 boost::shared_ptr 与 std::shared_ptr 相似）
- 声明：`template <class T> class intrusive_ptr;`
- `T` 是被引用对象的类型
- 通过调用用户提供的签名为 `void intrusive_ptr_add_ref (T*)` 的函数来添加新引用
- 通过调用用户提供的签名为 `void intrusive_ptr_release (T*)` 的函数来消除引用
- `intrusive_ptr_release` 负责在引用计数达到零时销毁底层对象

