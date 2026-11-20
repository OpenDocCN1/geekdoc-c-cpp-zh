+   * tree that provides strong references to data in nodes
+   * tree owns root node and each node owns its children
+   * accessor for node data returns object having pointer that keeps node alive

```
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