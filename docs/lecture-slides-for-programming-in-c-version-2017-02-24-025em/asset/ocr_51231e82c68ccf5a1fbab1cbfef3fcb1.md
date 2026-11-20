# Tree

+   * tree, where tree owns root node and each node owns its children
+   * recursive destruction of nodes may cause stack-overflow problems, especially for unbalanced trees (but such problems can be avoided by dismantling tree from bottom upwards)

```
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