

```
template <typename Button, typename Textbox>
class TemplateGUIFactory : public AbstractGUIFactory {
public:
    std::unique_ptr<AbstractButton> createButton() const override {
        return std::make_unique<Button>();
    }

    std::unique_ptr<AbstractTextbox> createTextbox() const override {
        return std::make_unique<Textbox>();
    }
};
```

使用 TemplateGUIFactory 时，关于生成哪些具体类型的决定被推迟到编译时的模板参数。这种变体消除了虚表查询开销，尽管代价是降低了运行时灵活性。此类模板的高级用法需要仔细管理代码膨胀和模板实例化开销，尤其是在拥有众多产品系列的大型系统中。

在现代 C++ 中，抽象工厂模式是设计要求相关对象系列之间具有一致性和互操作性的系统不可或缺的工具。通过将实例化逻辑抽象到专用的工厂接口中，开发人员能够创建其实现可以独立于使用情况演进的产品。使用依赖注入、日志装饰器、基于模板的设计和线程安全机制等高级集成，展示了该模式在复杂且对性能敏感的应用中的灵活性和强大功能。此类技术有助于构建可扩展、可维护和可扩展的系统，这些系统在不断变化的需求和不同的运行时条件下仍能保持健壮。

## 3.5 建造者模式

建造者模式是一种创建型设计模式，专为逐步构建复杂对象而设计，将构建过程与最终表示隔离开来。当对象需要大量配置选项，或其创建涉及众多相互依赖的步骤时，该模式尤其有利。在现代 C++ 中，建造者模式通过结合流式接口、移动语义和编译时断言来实现，以保证正确性和效率。

建造者模式背后的核心直觉是将对象的构建与其表示解耦。导演对象可以通过一系列建造者接口调用来协调构建过程；然而，高级实践者经常将构建逻辑直接嵌入到流式接口中。这种方法将开销降到最低，并利用 C++ 链式函数调用的能力，产生既富有表现力又类型安全的语法。

基本实现涉及一个声明用于逐步构建对象的方法的抽象建造者接口。构建过程中的每个步骤都对应于复杂对象特定方面的配置。具体建造者实现这些步骤并累积中间状态。最后，一个 build 方法将中间状态汇聚为最终产品，通常使用移动语义转移资源所有权。这种设计可以与其他设计模式（例如抽象工厂模式）集成，为对象创建提供一个全面的框架。

```
#include <string>
#include <vector>
#include <memory>
#include <stdexcept>
```

```
class House {
public:
    std::string foundation;
    std::string structure;
    std::string roof;
    std::vector<std::string> amenities;

    void display() const {
        // Implementation to display house details.
    }
};
```

```
class HouseBuilder {
public:
    virtual ~HouseBuilder() = default;
    virtual HouseBuilder& buildFoundation(const std::string& material) = 0;
    virtual HouseBuilder& buildStructure(const std::string& style) = 0;
    virtual HouseBuilder& buildRoof(const std::string& type) = 0;
    virtual HouseBuilder& addAmenity(const std::string& amenity) = 0;
    virtual std::unique_ptr<House> build() = 0;
};
```

```
class ConcreteHouseBuilder : public HouseBuilder {
private:
    std::unique_ptr<House> house;
public:
    ConcreteHouseBuilder() : house(std::make_unique<House>()) {}
};
```

```
HouseBuilder& buildFoundation(const std::string& material) override {
    house->foundation = material;
    return *this;
}
```

```
HouseBuilder& buildStructure(const std::string& style) override {
    house->structure = style;
    return *this;
}
```

```
HouseBuilder& buildRoof(const std::string& type) override {
    house->roof = type;
    return *this;
}
```

```
HouseBuilder& addAmenity(const std::string& amenity) override {
    house->amenities.push_back(amenity);
    return *this;
}
```

```
std::unique_ptr<House> build() override {
    if (house->foundation.empty() || house->structure.empty() || house->roof.empty())
        throw std::logic_error("Incomplete house specification.");
    return std::move(house);
}
```

在此示例中，ConcreteHouseBuilder 类封装了正在构建的 House 对象的状态。使用方法链（返回对 *this 的引用）支持流式接口。这种设计范式不仅澄清了对象构建中固有的操作顺序，还强制执行编译时类型安全。建造者在转移最终对象的所有权之前会检查完整性。

建造者模式的高级实现通常会引入编译时约束以进一步强制执行正确性。通过使用模板元编程，可以对构建过程的不变量进行编码，以确保某些步骤只执行一次，或按正确顺序执行。例如，可以使用奇异递归模板模式（CRTP）实现建造者的一种变体，从而产生一个在每个步骤都返回新类型的建造者。这种技术虽然增加了编译时复杂性，但提供了更高程度的正确性确定性。

```cpp
template <typename Derived>
class TypedHouseBuilder {
public:
    Derived& self() {
        return static_cast<Derived&>(*this);
    }
};
```

```
// Each step returns a new type representing the updated state.
auto foundation(const std::string& material) {
    auto next = static_cast<Derived*>(this)->template nextStage<0>();
    next->house_.foundation = material;
    return next;
}

// Additional stages for structure, roof, and amenities are similarly type-safe.
```

```cpp
class HouseFinalBuilder : public TypedHouseBuilder<HouseFinalBuilder> {
    friend class TypedHouseBuilder<HouseFinalBuilder>;
private:
    House house_;
public:
    std::unique_ptr<House> build() {
        if (house_.foundation.empty() || house_.structure.empty() || house_.roof.empty())
            throw std::logic_error("Incomplete house specification.");
        return std::make_unique<House>(std::move(house_));
    }
};
```

虽然上述代码片段为类型丰富的建造者提供了蓝图，但需要仔细管理模板实例化以避免过度的代码膨胀。在性能关键环境中，对这种技术的使用保持纪律至关重要。尽管如此，这些方法提供了额外的编译时验证层，确保复杂对象在实例化前符合所需的不变量。

将建造者模式与 RAII（资源获取即初始化）等资源管理范式集成是另一个高级主题。通过使用智能指针和作用域绑定的资源管理，建造者封装了对象构建过程中的错误处理。例如，如果构建过程中的某个步骤失败，建造者可以确保所有先前分配的资源都得到适当释放，从而在面对异常时保持系统稳定。

```
#include <memory>
#include <exception>

class ResourceHeavyObject {
private:
    // Resources that require explicit cleanup.
public:
    ResourceHeavyObject() {
        // Code that might throw an exception during initialization.
    }
    ~ResourceHeavyObject() {
        // Cleanup code.
    }
};

class HeavyObject {
public:
    std::unique_ptr<ResourceHeavyObject> resource;
    std::string configuration;
};

class HeavyObjectBuilder {
private:
    std::unique_ptr<HeavyObject> object;
public:
    HeavyObjectBuilder() : object(std::make_unique<HeavyObject>()) {}

    HeavyObjectBuilder& configureResource() {
        object->resource = std::make_unique<ResourceHeavyObject>();
        return *this;
    }

    HeavyObjectBuilder& setConfiguration(const std::string& config) {
        object->configuration = config;
        return *this;
    }

    std::unique_ptr<HeavyObject> build() {
```

