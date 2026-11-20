```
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
    std::shared_ptr<Node> root (std::make_shared<Node>(1));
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
```