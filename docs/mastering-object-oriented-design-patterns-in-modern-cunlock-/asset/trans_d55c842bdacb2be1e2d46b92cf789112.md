

```cpp
if (!object->resource || object->configuration.empty()) {
    throw std::logic_error("Incomplete heavy object build.");
}
    return std::move(object);
});
```

在此场景中，构建者封装了资源密集型对象的构建过程。配置步骤的顺序在运行时进行验证，并且如果构建过程被中断，资源会自动释放，从而维持异常安全性。高级开发者应集成静态分析器和线程检查器等工具，以确保资源管理问题能在开发周期早期被发现。

构建者模式在 C++ 库中设计领域特定语言（DSL）方面也有广泛应用。通过构建紧密模仿领域语言的构建者（利用方法链和富有表现力的函数名称），生成的代码变得自文档化且更易于维护。这种方法不仅提高了可读性，还封装了构建过程的复杂性，使客户端代码能够专注于高层逻辑。

```cpp
class Query {
public:
    std::string selectClause;
    std::string fromClause;
    std::string whereClause;

    std::string buildQuery() const {
        return "SELECT " + selectClause + " FROM " + fromClause +
               (whereClause.empty() ? "" : " WHERE " + whereClause);
    }
};
```

```cpp
class QueryBuilder {
private:
    Query query;

public:
    QueryBuilder& select(const std::string& fields) {
        query.selectClause = fields;
        return *this;
    }

    QueryBuilder& from(const std::string& table) {
        query.fromClause = table;
        return *this;
    }

    QueryBuilder& where(const std::string& condition) {
        query.whereClause = condition;
        return *this;
    }

    Query build() {
        if (query.selectClause.empty() || query.fromClause.empty()) {
            throw std::logic_error("Query must have SELECT and FROM clauses.");
        }
        return query;
    }
};
```

上述代码演示了构建 Query 对象的构建者。流式接口允许动态组合 SQL 语句，同时确保查询的必需部分存在。当该模式应用于 DSL 时，它提升了抽象层级，并在领域模型与其执行逻辑之间创建了无缝接口。

高级开发者可能会考虑将构建者模式与异步编程范式相结合。在需要将对象构建与其他操作并发执行的系统中，构建者可以调整为以线程安全的方式工作。一种方法是将构建过程解耦为独立阶段，每个阶段在单独的线程中运行。然后可以使用 future 或 promise 同步结果，从而加快整体构建时间。

```cpp
#include <future>
#include <thread>
class AsyncComplexObject {
public:
    int partA;
    int partB;
};
class AsyncBuilder {
private:
    AsyncComplexObject object;
public:
    std::future<AsyncBuilder&> buildPartAAsync() {
        return std::async(std::launch::async, [this]() -> AsyncBuilder& {
            // Simulate expensive computation.
            std::this_thread::sleep_for(std::chrono::milliseconds(100));
            object.partA = 42;
            return *this;
        });
    }

    std::future<AsyncBuilder&> buildPartBAsync() {
        return std::async(std::launch::async, [this]() -> AsyncBuilder& {
            // Simulate expensive computation.
            std::this_thread::sleep_for(std::chrono::milliseconds(100));
            object.partB = 84;
            return *this;
        });
    }

    AsyncComplexObject build() {
        if (object.partA == 0 || object.partB == 0) {
            throw std::logic_error("Incomplete asynchronous object construction.");
        }
        return object;
    }
};
```

这种异步变体展示了构建者模式在面对涉及长时间运行构建任务的性能瓶颈时的灵活性。通过将构建过程的部分卸载到单独的线程并同步其结果，可以在不牺牲线程安全性或资源完整性的前提下，优化整体对象构建以实现并发。

现代 C++ 中的构建者模式封装了一种不断演进的复杂性管理策略。它将重点从对象实例化转移到有意的构建过程，允许对中间状态和最终产品验证进行细粒度控制。无论是应用于配置复杂 UI 组件、在 DSL 中生成查询，还是异步构建资源密集型对象，该模式都使高级开发者能够以精确和清晰的方式构建强大且易于维护的系统。

## 3.6 原型模式

原型模式是一种创建型设计模式，其核心在于通过克隆来创建新对象，从而绕过使用 new 或复杂构造函数进行直接实例化的需求。当对象创建计算开销大、高度可配置，或受到使直接构建过程复杂化的动态变化影响时，这种方法尤其有价值。该模式强调使用一个原型实例，通过克隆操作进行复制，确保新对象是原对象的精确副本，并可根据需要进行潜在修改。

在现代 C++ 中，原型模式的实现利用多态、智能指针语义和深拷贝技术来高效管理复杂对象图。原型的一般契约由克隆接口定义，通常是一个虚拟成员函数，返回指向新对象的指针或智能指针。有效的原型实现的关键在于区分浅拷贝和深拷贝。浅拷贝复制直接成员值，可能会共享底层资源，而深拷贝递归复制所有拥有的对象，确保原对象与副本之间完全独立。

```cpp
#include <memory>
#include <string>
#include <vector>
#include <iostream>
```

```cpp
class Prototype {
public:
    virtual ~Prototype() = default;
    virtual std::unique_ptr<Prototype> clone() const = 0;
    virtual void print() const = 0;
};
```

```cpp
class ConcretePrototype : public Prototype {
public:
    ConcretePrototype(std::string data, std::vector<int> numbers)
        : data_(std::move(data)), numbers_(std::move(numbers)) {}

    ConcretePrototype(const ConcretePrototype& other)
        : data_(other.data_), numbers_(other.numbers_) {
        // Custom deep copy logic if required, such as duplicating dynamically
    }

    std::unique_ptr<Prototype> clone() const override {
        return std::make_unique<ConcretePrototype>(*this);
    }

    void print() const override {
        std::cout << "Data: " << data_ << "\nNumbers: ";
        for (const auto& num : numbers_) {
            std::cout << num << ' ';
        }
        std::cout << std::endl;
    }

private:
    std::string data_;
    std::vector<int> numbers_;
};
```

在上述示例中，ConcretePrototype 提供了一个 clone 方法，该方法利用拷贝构造函数对其成员执行深拷贝。使用 `std::unique_ptr` 确保新对象的所有权得到妥善管理，符合 RAII 原则并防止内存泄漏。高级用户必须仔细设计拷贝构造函数，以考虑非平凡的内部结构，尤其是在资源所有权在多个对象之间共享时。

一种常见的高级技术是实现原型注册表，它充当已获取原型的存储库。该注册表允许系统动态选择原型并按需克隆它。原型注册表在需要运行时灵活性的应用中特别强大，例如编辑器、模拟系统或插件架构，在这些架构中，对象由外部配置或用户输入定义。

```cpp
#include <unordered_map>
#include <string>
```

```cpp
class PrototypeRegistry {
public:
    using PrototypePtr = std::unique_ptr<Prototype>;
    void registerPrototype(const std::string& key, PrototypePtr prototype) {
        prototypes_[key] = std::move(prototype);
    }
    std::unique_ptr<Prototype> createInstance(const std::string& key) const {
        auto it = prototypes_.find(key);
        if (it != prototypes_.end()) {
            return it->second->clone();
        }
        return nullptr;
    }

private:
    std::unordered_map<std::string, PrototypePtr> prototypes_;
};
```

