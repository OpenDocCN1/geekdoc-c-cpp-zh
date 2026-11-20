

![](img/da2ec4e77cea642206efbf3f8d9a5caf_729_0.png)

创建新节点，由 root 引用

![](img/da2ec4e77cea642206efbf3f8d9a5caf_730_0.png)

- 创建新节点，将其设为根节点的左子节点（未设置父链接）

![](img/da2ec4e77cea642206efbf3f8d9a5caf_731_0.png)

为根节点的左子节点设置父链接

![](img/da2ec4e77cea642206efbf3f8d9a5caf_732_0.png)

销毁 root 后，两个节点均未被销毁

- `std::weak_ptr` 是 *智能指针*，它持有对由 `std::shared_ptr` 管理的对象的 *非拥有*（即，“弱”）引用

- 必须将 `weak_ptr` 转换为 `std::shared_ptr` 才能访问被引用对象

- 声明：
  `template <class T> class weak_ptr;`

- T 是被引用对象的类型

- `weak_ptr` 对象是 *可移动* 和 *可复制* 的

- `std::weak_ptr` 用于与 `std::shared_ptr` 一起打破循环引用

## 构造、销毁和赋值

| 成员名称 | 描述 |
| :--- | :--- |
| 构造函数 | 构造新的 `weak_ptr` |
| 析构函数 | 销毁 `weak_ptr` |
| `operator=` | 赋值 `weak_ptr` |

## 修改器

| 成员名称 | 描述 |
| :--- | :--- |
| `reset` | 替换被管理的对象 |
| `swap` | 交换被管理的对象 |

## 观察者

| 成员名称 | 描述 |
|---|---|
| 使用计数 | 返回指向同一被管理对象的 `shared_ptr` 对象数量 |
| 已过期 | 检查被引用对象是否已被删除 |
| 锁定 | 创建管理被引用对象的 `shared_ptr` |
| 所有者前序 | 提供基于所有者的弱指针排序 |

![](img/da2ec4e77cea642206efbf3f8d9a5caf_736_0.png)

- 每个 `shared_ptr<T>` 和 `weak_ptr<T>` 对象包含：
  - 指向类型 T 对象的指针（即，被管理对象或其子对象）
  - 指向控制块的指针

- 控制块包含：
  - 指向被管理对象的指针（用于删除）
  - 使用计数：指向该对象的 `shared_ptr` 实例数量
  - 弱计数：指向该对象的 `weak_ptr` 实例数量，如果使用计数非零则加一
  - 其他数据（即，删除器和分配器）

- 当使用计数达到零时，删除被管理对象

- 当弱计数达到零时，删除控制块（这也意味着使用计数也是零）

shared_ptr 析构函数伪代码:

```
decrement use count and if it reaches zero {
    delete managed object
    decrement weak count and if it reaches zero {
        delete control block
    }
}
```

weak_ptr 析构函数伪代码:

```
decrement weak count and if it reaches zero {
    delete control block
}
```

- 必须是线程安全的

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

![](img/da2ec4e77cea642206efbf3f8d9a5caf_740_0.png)

- 创建了新节点，由 root 引用

## 避免循环引用示例（续 2）

![](img/da2ec4e77cea642206efbf3f8d9a5caf_741_0.png)

创建了新节点，将其设为根节点的左子节点（未设置父链接）

## 避免循环引用示例（续 3）

![](img/da2ec4e77cea642206efbf3f8d9a5caf_742_0.png)

为根节点的左子节点设置父链接（该父链接为 weak_ptr）

## 避免循环引用示例（续 4）

![](img/da2ec4e77cea642206efbf3f8d9a5caf_743_0.png)

- 开始销毁 `root`；递减使用计数，其达到零

![](img/da2ec4e77cea642206efbf3f8d9a5caf_744_0.png)

- 开始销毁根节点；r 已被销毁；即将销毁 1

![](img/da2ec4e77cea642206efbf3f8d9a5caf_745_0.png)

- 开始销毁 1（在根节点中）；递减使用计数，其达到零

![](img/da2ec4e77cea642206efbf3f8d9a5caf_746_0.png)

- 开始销毁左节点

![](img/da2ec4e77cea642206efbf3f8d9a5caf_747_0.png)

- 开始销毁左节点中的 p；递减弱计数（其尚未达到零）

![](img/da2ec4e77cea642206efbf3f8d9a5caf_748_0.png)

- 已销毁左节点中的 p，并完成左节点的销毁

![](img/da2ec4e77cea642206efbf3f8d9a5caf_749_0.png)

- 左节点已被销毁

![](img/da2ec4e77cea642206efbf3f8d9a5caf_750_0.png)

- 继续销毁根节点中的 1；递减弱计数，其达到零

![](img/da2ec4e77cea642206efbf3f8d9a5caf_751_0.png)

- 已销毁根节点（先前已销毁）左子节点的控制块

![](img/da2ec4e77cea642206efbf3f8d9a5caf_752_0.png)

- 完成销毁根节点中的 l；已销毁根节点中的 p；并完成根节点的销毁

![](img/da2ec4e77cea642206efbf3f8d9a5caf_753_0.png)

- 根节点已被销毁

![](img/da2ec4e77cea642206efbf3f8d9a5caf_754_0.png)

- 继续销毁 root；递减弱计数，其达到零

![](img/da2ec4e77cea642206efbf3f8d9a5caf_755_0.png)

- 已销毁控制块

## 避免循环引用示例（续 17）

![](img/da2ec4e77cea642206efbf3f8d9a5caf_756_0.png)

- root 已被销毁

## 第 3.2.5 节

### boost::intrusive_ptr 类模板

- `boost::intrusive_ptr` 提供侵入式共享指针类型

- 除了是侵入式之外，与 `boost::shared_ptr` 类似（而 `boost::shared_ptr` 与 `std::shared_ptr` 类似）

- 声明：
  `template <class T> class intrusive_ptr;`

- T 是被引用对象的类型

- 通过调用用户提供的签名为 `void intrusive_ptr_add_ref(T*)` 的函数来添加新引用

- 通过调用用户提供的签名为 `void intrusive_ptr_release(T*)` 的函数来消除引用

- `intrusive_ptr_release` 负责在引用计数达到零时销毁底层对象

![](img/da2ec4e77cea642206efbf3f8d9a5caf_759_0.png)

- `intrusive_ptr` 本身的内存开销与原始指针相同

- 被管理对象（类型 T）必须提供引用计数手段，该手段通过用户提供的函数 intrusive_ptr_add_ref 和 intrusive_ptr_release 访问

```cpp
#include <boost/intrusive_ptr.hpp>
#include <iostream>
#include <string>
#include <cassert>

class Person {
public:
    Person(const std::string& name) : name_(name),
        refCount_(0) {}
    void hold() {++refCount_;}
    void release() {if (--refCount_ == 0) {delete this;}}
    unsigned refCount() const {return refCount_;}
private:
    ~Person() {std::cout << "dtor called\n";}
    std::string name_;
    unsigned refCount_; // reference count
};

void intrusive_ptr_add_ref(Person* p) {p->hold();}
void intrusive_ptr_release(Person* p) {p->release();}

int main() {
    boost::intrusive_ptr<Person> a(new Person("Bjarne"));
    {
        boost::intrusive_ptr<Person> b = a;
        assert(a->refCount() == 2);
    }
    assert(a->refCount() == 1);
}
```

