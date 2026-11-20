

## 第 3.2.6 节

### 智能指针使用示例

### 临时堆分配对象

- 在函数/块内部为临时用途创建堆分配对象
- 离开函数/块时对象将自动释放

```cpp
#include <memory>

void func() {
    // ...
    int size = /* ... */;
    auto buffer(std::make_unique<char[]>(size));
    // ... (use buffer)
    // when buffer destroyed, pointee automatically
    // freed
}
```

### 解耦的 Has-A 关系

- 与其将对象作为类成员，不如将对象存储在类外部，并将对象指针作为类成员
- 可能希望针对以下对象这样做：
  - 是可选的（例如，并非始终使用或延迟初始化）
  - 具有多个基类/派生类型之一
- 类对象中的指针拥有解耦对象

```cpp
#include <memory>

class Widget {
// ...
private:
// ...
    std::unique_ptr<Type> item_;
// decoupled object has type Type
};
```

- 数组存储在类对象外部，数组大小固定但在运行时确定

- 类对象拥有拥有解耦数组的指针

```cpp
#include <memory>

class Widget {
public:
    using Element = int;
    Widget(std::size_t size) :
        array_(std::make_unique<Element[]>(size),
        size_(size) {}
    // ...
private:
    // ...
    const std::unique_ptr<Element[]> array_;
    std::size_t size_;
};
```

- 接口和实现分布在两个类中：（即，句柄类和实体类）
- 称为指向实现（pimpl）惯用法
- 例如，可用于减少编译时依赖（以便加快编译速度）
- 类对象拥有拥有实现对象的指针

```cpp
#include <memory>

class Widget {
// ...
private:
    class Impl; // defined elsewhere
    const std::unique_ptr<Impl> impl_;
    // incomplete type Impl is allowed
    // ...
};
```

- 树，树拥有根节点，每个节点拥有其子节点
- 递归销毁节点可能导致栈溢出问题，尤其是对于不平衡树（但可以通过从下往上拆解树来避免此类问题）

```cpp
#include <memory>
#include <array>

class Tree {
public:
    class Node {
        // ...
    private:
        std::array<std::unique_ptr<Node>, 2> children_;
        // owning pointers (parent owns children)
        Node* parent_; // non-owning pointer
        // ...
    };
    // ...
private:
    std::unique_ptr<Node> root_;
    // ...
};
```

### 双向链表

- 双向链表，列表拥有第一个列表节点，每个列表节点拥有其后继节点
- 递归销毁节点可能导致栈溢出问题，对于足够大的列表（但通过额外工作可以避免深度递归）

```cpp
#include <memory>

class List {
public:
    class Node {
        // ...
    private:
        std::unique_ptr<Node> next_;
        // owning pointer (node owns successor)
        Node* prev_; // non-owning pointer
    };
    // ...
private:
    // ...
    std::unique_ptr<Node> head_;
};
```

### 提供强引用的树

- 为节点中的数据提供强引用的树
- 树拥有根节点，每个节点拥有其子节点
- 节点数据的访问器返回持有使节点保持存活的指针的对象

```cpp
#include <memory>

#include <array>

class Tree {
public:
    using Data = /* ... */;
    class Node {
        // ...
    private:
        std::array<std::shared_ptr<Node>, 2> children_;
        std::weak_ptr<Node> parent_;
        Data data_;
    };
    std::shared_ptr<Data> find(/* ... */) {
        std::shared_ptr<Node> sp;
        // ...
        return {sp, &(sp->data)};
        // use shared_ptr aliasing constructor
    }
private:
    std::shared_ptr<Node> root_;
};
```

- 封装的有向无环图（DAG），图拥有根节点，每个节点拥有其子节点

- 图对象中的指针拥有根节点

- 每个节点对象中的指针拥有子节点

```cpp
#include <memory>
#include <vector>

class Dag {
public:
    class Node {
    // ...
    private:
        std::vector<std::shared_ptr<Node>> children_;
        // owning pointers
        std::vector<Node*> parents_;
        // non-owning pointers
        // ...
    };

private:
    std::vector<std::shared_ptr<Node>> roots_;
    // owning pointers
};
```

- 在堆上返回对象的工厂函数
- 如果对象不会被共享，工厂函数应使用 `std::unique_ptr`
- 如果对象会被共享，工厂函数应使用 `std::shared_ptr`
- 如果共享和非共享情况都很常见，请分别使用 `std::unique_ptr` 和 `std::shared_ptr` 提供工厂函数

```cpp
#include <memory>

std::unique_ptr<Widget> makeWidget() {
    return std::make_unique<Widget>();
}

std::shared_ptr<Gadget> makeGadget() {
    return std::make_shared<Gadget>();
}
```

### 带缓存的工厂函数

- 堆上的对象缓存
- 缓存中的对象只有在有外部用户时才应继续存活
- 返回给用户的对象是拥有指针
- 缓存条目持有指向相应对象的非拥有指针

```cpp
#include <memory>

std::shared_ptr<Widget> makeWidget(int id) {
    static std::map<int, std::weak_ptr<Widget>> cache;
    static std::mutex mut;
    std::lock_guard<std::mutex> lock(mut);
    auto sp = cache[id].lock();
    if (!sp) {
        sp = std::make_shared<Widget>(id);
        cache[id] = sp;
    }
    return sp;
}
```

## 第 3.2.7 节

## 参考文献

1. Michael VanLoon，闪电演讲：智能指针解剖，CppCon，美国华盛顿州贝尔维尤，2014年9月9日。在线可用 https://youtu.be/bxaj_0o4XAI.

2. Herb Sutter，默认无泄漏的 C++……，CppCon，美国华盛顿州贝尔维尤，2016年9月23日。在线可用 https://youtu.be/JfmTagWcqoE.

## 第 3.3 节

## 第 3.3.1 节

### 简介

- 异常是处理异常（即非正常）情况的语言机制
- 异常情况或许最好被理解为代码无法完成其被要求执行的操作的情况，并且通常（但不总是）对应于错误条件
- 异常常用于错误处理
- 异常将信息从错误检测点传播到错误处理点
- 遇到无法处理的错误的代码抛出异常
- 想要处理错误的代码捕获异常并执行处理错误所需的处理
- 异常提供了一种将错误检测与错误处理分开的便捷方式

## 问题

![](img/da2ec4e77cea642206efbf3f8d9a5caf_777_0.png)

- 在低级代码中检测到错误
- 希望在高级代码中处理错误
- 必须将错误信息沿调用链向上传播

- 如果发生任何错误，终止程序
  - 过于严苛

- 从函数返回错误代码（通过返回值、引用参数或全局对象），并让调用者检查错误代码
  - 默认情况下忽略错误（即需要显式操作来检查错误条件）
  - 调用者可能忘记检查错误代码，导致错误未被发现
  - 代码可能会因大量错误代码检查而变得杂乱，从而不利于代码的可读性和可维护性

- 检测到错误时调用错误处理程序
  - 处理程序可能无法或不切实际地从特定错误中恢复（例如，处理程序可能无法访问恢复错误所需的所有信息）

### 示例：传统错误处理

```
1 #include <iostream>
2
3 bool func3() {
4     bool success = false;
5     // ...
6     // return success;
7 }
8
9 bool func2() {
10     if (!func3()) {return false;}
11     // ...
12     return true;
13 }
14
15 bool func1() {
16     if (!func2()) {return false;}
17     // ...
18     return true;
19 }
20
21 int main() {
22     if (!func1()) {
23         std::cout << "failed\n";
24         return 1;
25     }
26     // ...
27 }
```

