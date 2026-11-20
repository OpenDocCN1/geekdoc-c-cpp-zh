
![](img/c86dde5803a22b036ed54d757bc4f205_549_0.png)

- intrusive_ptr itself has same memory cost as raw pointer
- managed object (of type T) must provide means for reference counting, which is accessed through user-provided functions intrusive_ptr_add_ref and intrusive_ptr_release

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

## Section 3.1.6

### Smart-Pointer Usage Examples

- create heap-allocated object for temporary use inside function/block
- object will be automatically deallocated upon leaving function/block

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

### Decoupled Has-A Relationship

- instead of making object member of class, store object outside class and make pointer to object member of class
- might want to do this for object that:
  - is optional (e.g., is not always used or is lazily initialized)
  - has one of several base/derived types
- pointer in class object owns decoupled object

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

### Decoupled Fixed-But-Dynamically-Sized Array

- array stored outside class object, where array size fixed but determined at run time
- class object has pointer that owns decoupled array

```cpp
#include <memory>

class Widget {
public:
    using Element = int;
    Widget(std::size_t size) :
        array_(std::make_unique<Element []>(size),
        size_(size) {}
    // ...
private:
    // ...
    const std::unique_ptr<Element []> array_;
    std::size_t size_;
};
```

### Pimpl Idiom

- interface and implementation split across two classes: (i.e., handle class and body class)
- known as pointer to implementation (pimpl) idiom
- can be used, for example, to reduce compile-time dependencies (to facilitate faster compiles)
- class object has pointer that owns implementation object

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

### Tree

- tree, where tree owns root node and each node owns its children
- recursive destruction of nodes may cause stack-overflow problems, especially for unbalanced trees (but such problems can be avoided by dismantling tree from bottom upwards)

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

### Doubly-Linked List

- doubly-linked list, where list owns first list node and each list node owns its successor
- recursive destruction of nodes can cause stack-overflow problems, for sufficiently large lists (but deep recursions can be avoided with extra work)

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

- tree that provides strong references to data in nodes
- tree owns root node and each node owns its children
- accessor for node data returns object having pointer that keeps node alive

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
    }
    // use shared_ptr aliasing constructor
}
private:
    std::shared_ptr<Node> root_;
};
```

### Directed Acyclic Graph

- encapsulated directed acyclic graph (DAG), where graph owns root nodes and each node owns its children
- pointers in graph object own root nodes
- pointers in each node object owns children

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

### Factory Function

- factory function that returns object on heap
- factory function should use `std::unique_ptr` if object will not be shared
- factory function should use `std::shared_ptr` if object will be shared
- provide factory functions using each of `std::unique_ptr` and `std::shared_ptr` if both sharing and non-sharing cases are common

```cpp
#include <memory>

std::unique_ptr<Widget> makeWidget() {
    return std::make_unique<Widget>();
}

std::shared_ptr<Gadget> makeGadget() {
    return std::make_shared<Gadget>();
}
```

### Factory Function With Cache

- cache of objects on heap
- object in cache should only continue to live while it has external user
- object returned to user is owning pointer
- cache entries have non-owning pointers to corresponding objects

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

## Section 3.1.7

### References

Michael VanLoon, Lightning Talk: Anatomy of a Smart Pointer, CppCon, Bellevue, WA, USA, Sept. 9, 2014. https://youtu.be/bxaj_0o4XAI

Herb Sutter, Leak-Freedom in C++... By Default, CppCon, Bellevue, WA, USA, Sept. 23, 2016. https://youtu.be/JfmTagWcqoE

## Section 3.2

### Exceptions

### Section 3.2.1

### Introduction

### Exceptions

- exceptions are language mechanism for handling exceptional (i.e., abnormal) situations
- exceptional situation perhaps best thought of as case when code could not do what it was asked to do and usually (but not always) corresponds to error condition
- exceptions often employed for error handling
- exceptions propagate information from point where error detected to point where error handled
- code that encounters error that it is unable to handle throws exception
- code that wants to handle error catches exception and performs processing necessary to handle error
- exceptions provide convenient way in which to separate error detection from error handling

![](img/c86dde5803a22b036ed54d757bc4f205_567_0.png)

- error detected in low-level code
- want to handle error in high-level code
- must propagate error information up call chain
