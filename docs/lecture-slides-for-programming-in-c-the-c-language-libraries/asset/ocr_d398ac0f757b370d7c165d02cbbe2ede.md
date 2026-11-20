# Doubly-Linked List

+   - doubly-linked list, where list owns first list node and each list node owns its successor
+   - recursive destruction of nodes can cause stack-overflow problems, for sufficiently large lists (but deep recursions can be avoided with extra work)

```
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