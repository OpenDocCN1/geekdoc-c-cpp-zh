```
void createCycle() {
    auto nodeA = std::make_shared<Node>();
    auto nodeB = std::make_shared<Node>();
    nodeA->neighbors.push_back(nodeB);
    nodeB->neighbors.push_back(nodeA);
    // Both nodeA and nodeB persist beyond the function scope.
}
```

To address this, smart pointer cycles must be broken using std::weak_ptr. Refining the previous example with weak pointers in appropriate locations avoids incrementing the reference count unnecessarily:

```
#include <memory>
#include <vector>

struct Node {
    std::vector<std::weak_ptr<Node>> neighbors;
};
```

```
void createAcyclicGraph() {
    auto nodeA = std::make_shared<Node>();
    auto nodeB = std::make_shared<Node>();
    nodeA->neighbors.push_back(nodeB);
    nodeB->neighbors.push_back(nodeA);
    // Properly managed, nodes can be deallocated when no longer in scope.
}
```

Memory leaks can also occur through subtle container usage. STL containers such as std::vector or std::map can accumulate pointers that are not released if the container's lifecycle is not properly managed. In such cases, combining RAII practices with container clearing and smart pointer usage eliminates the risks. For example, storing instances of std::unique_ptr within containers enforces the deallocation of owned objects when the container is destroyed or cleared:

```
#include <vector>
#include <memory>

struct Resource { };
```

```
void containerLeakDemo() {
    std::vector<std::unique_ptr<Resource>> resources;
}
```