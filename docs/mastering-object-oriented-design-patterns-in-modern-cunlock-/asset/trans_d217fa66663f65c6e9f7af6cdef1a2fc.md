

暴露 const 迭代器和反向迭代器以允许不同的访问模式。此类扩展可以通过利用标准库的 std::reverse_iterator 包装器或手动实现类似语义来实现。

虽然上述代码专注于基于连续数组的容器，但许多应用程序需要遍历更复杂的数据结构（例如，树、图或哈希表）。在这些情况下，迭代器模式必须考虑非线性内存布局以及迭代过程中可能发生的结构可变性。例如，树的自定义迭代器通常需要维护一个堆栈来跟踪遍历状态。请考虑二叉搜索树的中序迭代器。迭代器必须动态导航左右子节点指针，同时确保每个元素恰好被访问一次：

```
#include <stack>
#include <iterator>
#include <stdexcept>

template<typename T>
struct TreeNode {
    T value;
    TreeNode* left;
    TreeNode* right;
    TreeNode(const T& val) : value(val), left(nullptr), right(nullptr) {}
};

template<typename T>
class BST {
    TreeNode<T>* root;
public:
    BST() : root(nullptr) {}
    // Methods to insert, find, delete, etc.

    class iterator {
        std::stack<TreeNode<T>*> nodeStack;
        void pushLeft(TreeNode<T>* node) {
            while (node) {
                nodeStack.push(node);
                node = node->left;
            }
        }

    public:
        using iterator_category = std::input_iterator_tag;
        using value_type         = T;
        using difference_type    = std::ptrdiff_t;
        using pointer            = T*;
        using reference          = T&;

        iterator(TreeNode<T>* root) { pushLeft(root); }
        iterator() = default; // end iterator

        reference operator*() const {
            if (nodeStack.empty())
                throw std::out_of_range("Iterator out of bounds");
            return nodeStack.top()->value;
        }

        pointer operator->() const { return &(operator*()); }

        iterator& operator++() {
            if (nodeStack.empty())
                throw std::out_of_range("Iterator cannot be incremented");
            TreeNode<T>* node = nodeStack.top();
            nodeStack.pop();
            if (node->right)
                pushLeft(node->right);
            return *this;
        }

        iterator operator++(int) {
            iterator tmp(*this);
            ++(*this);
            return tmp;
        }

        bool operator==(const iterator& other) const {
            if (nodeStack.empty() || other.nodeStack.empty())
                return nodeStack.empty() && other.nodeStack.empty();
            return nodeStack.top() == other.nodeStack.top();
        }

        bool operator!=(const iterator& other) const {
            return !(*this == other);
        }
    };

    iterator begin() { return iterator(root); }
    iterator end() { return iterator(); }
};
```

上述二叉搜索树迭代器示例使用堆栈以中序序列遍历节点。它说明了遍历层次化数据结构所固有的挑战，包括对结束条件的错误处理。高级算法可能涉及缓存遍历路径或使用线索化二叉树来消除对辅助堆栈的需求，从而减少内存分配和释放的开销。

迭代器失效是高级程序员必须解决的另一个问题。在许多数据结构中，插入、删除或重组元素等修改可能会使现有迭代器失效。为降低此类风险，建议在容器接口中设计有关迭代器有效性的清晰文档。高级容器可以实现版本控制机制或使用观察者模式来通知迭代器修改，从而防止并发遍历操作期间出现未定义行为。

性能考量进一步影响迭代器设计。当迭代器用于紧密计算循环时，现代编译器会对内联函数和循环展开进行积极优化。然而，过度抽象可能会阻碍这些优化。在对性能敏感的场景中，内联迭代器或通过模板特化进行迭代器定制可能会带来可衡量的改进。例如，在遍历具有可预测内存布局的数据结构时，确保迭代器遵循随机访问语义，允许使用高效算法和向量化指令。

迭代器模式在实现泛型编程方面也发挥着至关重要的作用。通过抽象迭代逻辑，算法可以以与容器无关的方式编写。鼓励高级程序员设计自定义算法以接受一对迭代器，而不是特定的容器类型。这不仅最大化了代码重用，还符合 STL 倡导的范式。例如，可以实现一个泛型排序算法，接受由两个迭代器定义的范围，并根据迭代器类别应用优化的排序启发式：

```cpp
#include <algorithm>
#include <iterator>

template <typename RandomAccessIterator>
void mySort(RandomAccessIterator first, RandomAccessIterator last) {
    // Use iterator_category to select the optimal sorting algorithm
    using category = typename std::iterator_traits<RandomAccessIterator>::iterator_category;
    if constexpr (std::is_same_v<category, std::random_access_iterator_tag>) {
        std::sort(first, last);
    } else {
      // Fallback for non-random access iterators (e.g., insertion sort)
      for (auto i = first; i != last; ++i) {
        for (auto j = std::next(i); j != last; ++j) {
          if (*j < *i) {
            std::iter_swap(i, j);
          }
        }
      }
    }
}
```

在此，mySort 利用关于迭代器类别的编译时信息来选择最佳算法。if constexpr 与迭代器特性的这种结合，体现了如何将现代 C++ 特性与迭代器模式集成，以在不牺牲通用性的前提下实现高性能。

此外，迭代器适配器（例如 std::reverse_iterator 和 std::istream_iterator）展示了如何扩展迭代器模式以提供额外语义。高级程序员通常设计自定义迭代器适配器来施加过滤器、转换，甚至无缝合并多个迭代器流。此类适配器不仅在简单接口背后封装了复杂行为，还促进了代码重用并增强了整体设计的表达力。

除了这些技术构造之外，对自定义迭代器进行严格测试至关重要。高级开发人员应采用单元测试框架来验证迭代器是否遵守所有预期的不变量，特别是在空容器、并发修改或接近边界条件的迭代器算术等边缘情况下。性能分析也应该是开发过程的组成部分，以确保抽象开销不会抵消设计良好的迭代器抽象的好处。

迭代器模式仍然是现代 C++ 设计中的基本概念，既提供了封装遍历逻辑的标准化机制，也为实现泛型算法提供了框架。通过利用模板元编程、迭代器特性和高级错误处理策略，开发人员可以实现强大、高效且灵活的迭代器，这些迭代器可以与标准和自定义容器类型无缝集成。迭代器设计与泛型编程原则之间的这种深度集成不仅促进了代码的简单性和重用性，还对高级 C++ 系统的整体性能和可维护性做出了重大贡献。

## 5.6 中介者模式

中介者模式定义了一个封装一组对象之间复杂交互的对象，通过消除对象之间的直接依赖，有效地促进松耦合。这种解耦使系统能够更灵活地演进，因为同事对象只需与中介者交互，而无需直接相互交互。在高级 C++ 系统中，尤其是那些采用并发或分布式架构构建的系统，中介者模式可以借助智能指针、异步消息传递甚至模板元编程等现代语言特性进行增强，以实现高性能和可维护性。

中介者模式的传统设计涉及定义声明通知方法的抽象中介者接口。同事持有中介者的引用，并在其状态改变时调用它。中介者随后协调同事之间的通信。这种间接通信避免了依赖的泛滥，并允许在不影响其他组件的情况下修改、替换或扩展组件。例如，在具有多个 UI 组件或网络服务的系统中，中介者可以集中处理路由事件、处理业务规则甚至实现上下文敏感行为等逻辑。

C++ 中的经典实现首先为同事和中介者定义抽象基类。在以下示例代码中，每当发生事件时，每个同事都会调用中介者的 notify 方法。中介者反过来应用特定逻辑来确定如何将事件传播到其他同事：

```
#include <iostream>
#include <string>
#include <memory>
#include <vector>

class Colleague; // Forward declaration

class Mediator {
public:
    virtual ~Mediator() = default;
    virtual void notify(Colleague* sender, const std::string& event) = 0;
};

class Colleague {
protected:
    Mediator* mediator_; // Non-owning pointer
public:
    explicit Colleague(Mediator* mediator) : mediator_(mediator) {}
```

