

将技术整合为一套连贯的策略，以强制执行清晰的边界、保持不变量正确性并提供性能。通过 Pimpl、非虚拟接口和基于策略的设计等技术，刻意将接口与实现分离，对于开发能够随时间优雅演进的健壮系统至关重要。

## 1.3 继承策略

健壮的 C++ 应用程序设计需要对继承策略及其对系统复杂性、性能和可维护性的后续影响有细致入微的理解。继承虽然是代码复用和抽象的强大机制，但需要刻意设计以避免紧密耦合、接口解析歧义以及由于动态分派导致的性能开销等陷阱。高级开发者必须考虑一系列继承策略，包括接口继承、实现继承、基于混入的设计和基于策略的设计，每种策略都有其独特的权衡。

C++ 中继承的一个基础方面是接口继承与实现继承的区别。接口继承仅专注于使用抽象基类定义契约，不提供任何具体行为。这种方法强制执行接口与实现的严格分离。例如，声明虚函数的抽象基类可用于指定精简契约。然而，当继承实现时，基类会向派生类贡献具体行为。这种设计可能通过减少冗余来简化代码，但也可能从基类传播意外的副作用，从而破坏封装性。高级开发者必须权衡这些考量，并在需要清晰抽象边界时优先选择接口继承。

```
class IShape {
public:
    virtual void draw() const = 0;
    virtual ~IShape() = default;
};

class Circle : public IShape {
public:
    void draw() const override {
        // Drawing implementation specific for Circle.
    }
};

class Rectangle : public IShape {
public:
    void draw() const override {
        // Drawing implementation specific for Rectangle.
    }
};
```

考量还延伸到继承期间提供的访问控制级别。公有继承、保护继承和私有继承提供不同的可见性保证。公有继承模拟“是一种”关系，确保基类的接口保持可访问。相比之下，保护继承将基类成员的访问限制在后代中，从而有效地允许代码复用而不向客户端暴露完整接口。当希望在不暴露基类接口的情况下复用实现时，使用私有继承。这些模式之间的细微差别在为大型代码库中的维护设计类层次结构时至关重要。

多重继承引入了额外的复杂性，特别是在派生类从多个具有重叠成员接口的基类继承时解决由此产生的歧义。菱形问题体现了此类歧义，并通过虚拟继承来缓解。虚拟继承确保即使有多条路径导致其包含，公共基类也只有一个实例，但由于额外的指针间接和构造函数复杂性，它会带来额外的运行时开销和潜在的性能下降。请考虑以下菱形继承示例：

```
class Base {
public:
    Base() { /* Base initialization */ }
    virtual ~Base() = default;
};

class DerivedA : virtual public Base {
public:
    DerivedA() { /* DerivedA-specific initialization */ }
};

class DerivedB : virtual public Base {
public:
    DerivedB() { /* DerivedB-specific initialization */ }
};

class FinalDerived : public DerivedA, public DerivedB {
public:
    FinalDerived() { /* FinalDerived-specific initialization */ }
};

int main() {
    FinalDerived instance;
    return 0;
}
```

虚拟继承虽然有用，但需要仔细管理对象布局和构造函数初始化顺序。高级开发者通常使用静态分析和自定义分配器来优化此类复杂层次结构的性能特征。

另一种复杂的策略是混入类组合方法。混入本质上是设计为由多个类继承的类，用于添加通用功能而不规定基对象类型。在 C++ 中，混入设计可以使用模板来实现，从而将静态多态的优势与代码复用相结合。例如，奇异递归模板模式（CRTP）支持编译时多态，消除了与虚表（vtable）查找相关的运行时开销。基于 CRTP 的混入解决方案可以如下实现：

```
template <typename Derived>
class Printable {
public:
    void print() const {
        // Static cast ensures the derived class implements toString().
        std::cout << static_cast<const Derived*>(this)->toString() << std::endl;
    }
};

class Document : public Printable<Document> {
public:
    std::string toString() const {
        return "Document Contents";
    }
};

int main() {
    Document doc;
    doc.print(); // Compile-time resolution without dynamic dispatch.
    return 0;
}
```

当性能是关键考量时，CRTP 特别有利，并且它使用编译时检查来强制执行接口契约。缺点是失去了运行时多态，在某些情况下这可能是不可接受的。

基于策略的设计通过利用模板引入高度可配置性，进一步细化了继承策略。基于策略的设计不完全依赖虚函数，而是通过用策略类参数化类来将行为选择与类层次结构解耦。这种方法提供了一个灵活的框架，用于在编译时调整行为，特别适用于设计必须在不同约束下运行而不牺牲性能的库。基于策略的类示例如下：

```
template <typename ErrorPolicy>
class NetworkConnection {
public:
    void connect(const std::string& url) {
        if (!establishConnection(url)) {
            // Delegate error handling to the policy.
            ErrorPolicy::handleError("Connection failed");
        }
    }

private:
    bool establishConnection(const std::string& url) {
        // Stub for connection logic.
        return false;
    }
};

struct ExceptionErrorPolicy {
    static void handleError(const std::string& msg) {
        throw std::runtime_error(msg);
    }
};

struct LogErrorPolicy {
    static void handleError(const std::string& msg) {
        std::cerr << "Error: " << msg << std::endl;
    }
};

int main() {
    NetworkConnection<ExceptionErrorPolicy> conn;
    try {
        conn.connect("http://example.com");
    } catch (const std::exception& e) {
        std::cerr << "Caught exception: " << e.what() << std::endl;
    }
    return 0;
}
```

基于策略的设计使开发高度可复用的组件成为可能。将错误处理行为与主要功能解耦，允许根据应用程序要求互换组件行为。

此外，继承策略可以包含使用非虚拟接口（NVI）惯用法来控制层次结构实现中的行为。在 NVI 设计中，公有非虚函数定义固定的算法结构，而保护的虚函数实现算法的可变部分。这种结构确保派生类遵循严格的行为模式，同时仍然支持必要的定制。该模式在容易出错或对安全性至关重要的系统中特别有价值，因为在这些系统中接口稳定性至关重要。

```
class BaseProcessor {
public:
    void process() final {
        preProcess();
        doProcess();
        postProcess();
    }

    virtual ~BaseProcessor() = default;

protected:
    virtual void doProcess() = 0;

private:
    void preProcess() {
        // Pre-processing steps that are invariant
    }

    void postProcess() {
        // Post-processing that validates invariant conditions
    }
};

class CustomProcessor : public BaseProcessor {
protected:
    void doProcess() override {

