

```cpp
#include <iostream>
#include <memory>
#include <vector>

// Forward declarations for Visitor
class Leaf;
class Composite;

// Visitor interface for double dispatch
class Visitor {
public:
    virtual void visit(const Leaf& leaf) = 0;
    virtual void visit(const Composite& composite) = 0;
    virtual ~Visitor() = default;
};

// Component interface with accept method for Visitor support
class Component {
public:
    virtual void operation() const = 0;
    virtual void accept(Visitor& visitor) const = 0;
    virtual ~Component() = default;
};

class Leaf : public Component {
public:
    void operation() const override {
        std::cout << "Leaf: performing operation." << std::endl;
    }

    void accept(Visitor& visitor) const override {
        visitor.visit(*this);
    }
};

class Composite : public Component {
private:
    std::vector<std::unique_ptr<Component>> children;

public:
    void add(std::unique_ptr<Component> component) {
        children.push_back(std::move(component));
    }

    void operation() const override {
        std::cout << "Composite: beginning operation." << std::endl;
        for (const auto& child : children) {
            child->operation();
        }
        std::cout << "Composite: ending operation." << std::endl;
    }

    void accept(Visitor& visitor) const override {
        visitor.visit(*this);
        for (const auto& child : children)
            child->accept(visitor);
    }
};

class ConcreteVisitor : public Visitor {
public:
    void visit(const Leaf& leaf) override {
        std::cout << "Visitor processing Leaf." << std::endl;
    }

    void visit(const Composite& composite) override {
        std::cout << "Visitor processing Composite." << std::endl;
    }
};

int main() {
    auto root = std::make_unique<Composite>();
    root->add(std::make_unique<Leaf>());
    auto branch = std::make_unique<Composite>();
    branch->add(std::make_unique<Leaf>());
    branch->add(std::make_unique<Leaf>());
    root->add(std::move(branch));

    ConcreteVisitor visitor;
    root->accept(visitor);

    return 0;
}
```

本示例说明如何将访问者模式添加到组合结构中，从而实现操作与对象层次结构的分离。组件接口通过 accept() 方法进行扩展，强制执行允许访问者遍历组合结构的契约。访问者本身负责执行特定于类型的操作，确保组合结构保持对扩展开放、对修改关闭。

在组合结构中，优化和内存管理代表了进一步的高级探索方向。当深层树可能导致栈溢出时，组合操作的递归非常适合尾调用优化或显式迭代方法。手动栈模拟等技术在性能关键场景中仍然很有用。此外，在组合操作中使用移动语义可以在重构树时最大限度地减少复制开销。可以集成对象池和基于区域的分配等高级内存管理概念，以减少碎片并提高缓存性能，尤其是在频繁创建和销毁组合的系统中。

另一个有用的技巧是允许组合组件公开额外的接口，以提供对树结构和内容的洞察。例如，通过多态接口启用运行时类型识别和动态转换，可以促进对组合结构的调试和动态查询。但是，此类技术应谨慎使用，因为它们可能会因增加开销而影响运行时性能。

在多线程环境中管理组合结构时，必须密切关注遍历和修改的并发问题。高级技术包括应用并发数据结构和无锁算法来管理子指针。在多个线程遍历或修改组合的场景中，细粒度锁定策略或将树划分为线程局部子树可以缓解竞争。使用现代 C++ 并发原语（如 std::shared_mutex）有助于在保持可接受性能水平的同时实现安全的并发访问。

组合模式的一个高级扩展是其与按契约设计原则的集成。可以将显式的前置条件和后置条件嵌入组件操作中，通常通过静态断言或运行时契约检查来强制执行。这种方法可以构建更健壮的系统，并通过验证递归调用过程中不变条件始终成立，简化复杂层次结构中的调试。

通过使用模板参数化组件接口，组合模式的灵活性得到了进一步增强。这种泛型方法允许在编译时检查组件功能，并可以生成针对给定类型优化的专用组合结构。例如，在处理每个叶子或组合都包含坐标数据的图形对象时，基于模板的组合可以强制执行类型安全，并直接在组合中促进边界框计算等操作，从而消除对大量运行时类型检查的需求。

因此，组合模式为管理复杂的层次结构提供了一个强健的解决方案。通过确保单个对象和对象组都遵循相同的接口，该模式简化了客户端代码，并实现了高度的可重用性和灵活性。通过精心设计、增强的内存管理以及对现代 C++ 高级特性的谨慎集成，组合模式使经验丰富的程序员能够构建可扩展、可维护的系统，以精确和高效的方式处理复杂性。

## 4.5 装饰器模式

装饰器模式提供了一种结构性解决方案，用于在不更改对象接口的情况下动态地向对象附加额外职责。当使用类继承来扩展功能变得笨拙或导致子类指数级增殖时，这种设计策略尤其有利。高级 C++ 开发人员通常将装饰器模式作为子类化的替代方案，利用其灵活性以高度模块化和可重用的方式组合行为。

在经典的装饰器范式中，抽象组件定义了可以向其添加职责的对象的接口。具体组件实现这些接口，而装饰器维护对组件的引用并将调用转发给它，可能会修改或增强行为。该模式的关键洞察在于其对递归组合的支持；也就是说，装饰器不仅可以包装具体组件，还可以包装其他装饰器，从而允许组合日志记录、缓存或输入验证等横切关注点。

C++ 中典型的动态装饰器是使用继承和组合实现的。考虑一个简单的示例，该示例定义了带有单个 operation() 方法的 Component 接口。ConcreteComponent 提供基线功能，而 Decorator 类持有 Component 实例的指针并扩展其行为：

```cpp
#include <iostream>
#include <memory>

// Component interface declaring common functionalities
class Component {
public:
    virtual void operation() const = 0;
    virtual ~Component() = default;
};
```

```cpp
// Concrete component with fundamental operations
class ConcreteComponent : public Component {
public:
    void operation() const override {
        std::cout << "ConcreteComponent: Executing core operation." << std::endl;
    }
};

// Base decorator class adhering to Component interface
class Decorator : public Component {
protected:
    std::unique_ptr<Component> component;
public:
    explicit Decorator(std::unique_ptr<Component> comp)
        : component(std::move(comp)) {}

    void operation() const override {
        if (component) {
            component->operation();
        }
    }
};

// Decorator to add additional responsibilities dynamically
class LoggingDecorator : public Decorator {
public:
    explicit LoggingDecorator(std::unique_ptr<Component> comp)
        : Decorator(std::move(comp)) {}

    void operation() const override {
        std::cout << "LoggingDecorator: Before operation." << std::endl;
        Decorator::operation();
        std::cout << "LoggingDecorator: After operation." << std::endl;
    }
};

int main() {
    std::unique_ptr<Component> component =
        std::make_unique<LoggingDecorator>(
            std::make_unique<ConcreteComponent>()
```
