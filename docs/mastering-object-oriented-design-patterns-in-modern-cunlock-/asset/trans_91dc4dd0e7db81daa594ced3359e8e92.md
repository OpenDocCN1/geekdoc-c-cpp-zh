

#ifdef ENABLE_CONTRACTS
#define CONTRACT_CHECK(expr, msg) \\
 do { if (!(expr)) throw std::logic_error("Contract failed: " msg); } while(0)
#else
#define CONTRACT_CHECK(expr, msg) ((void)0)
#endif

此类宏可以散布在整个代码库中，允许根据构建配置全局切换合约检查。高级开发人员必须仔细管理和记录这些配置，确保不同构建环境之间的一致性。

将按契约设计与现代 C++ 相结合，还需要权衡性能得失。虽然合约因额外检查而增加开销，但它们在代码清晰度和错误预防方面提供了显著优势。静态分析器、性能分析器和单元测试等工具可帮助识别热点路径，在其中可以有条件地禁用合约而不牺牲整体完整性。在高度优化的系统中，合约的战略性放置——结合性能分析数据——有助于在正确性与性能之间取得平衡。

对 lambda 表达式和函数对象的实验进一步增强了合约检查的适应性。例如，合约可以设计为接受表示待验证条件的 lambda 表达式的高阶函数，将逻辑封装在可重用的组件中。这种方法促进了模块化，并可以带来更具表现力的合约定义。请考虑一个将合约逻辑提取为可重用函数的示例：

```
#include <functional>
#include <stdexcept>

template <typename Condition>
void enforce(Condition cond, const char* msg) {
    if (!cond())
        throw std::logic_error(msg);
}

class Matrix {
public:
    Matrix(size_t rows, size_t cols) : m_rows(rows), m_cols(cols) {
        enforce([&] { return rows > 0 && cols > 0; },
                "Matrix dimensions must be positive");
    }
    double at(size_t i, size_t j) const {
        enforce([&] { return i < m_rows && j < m_cols; },
                "Index out of bounds in Matrix::at");
        return data[i * m_cols + j];
    }

    void set(size_t i, size_t j, double value) {
        enforce([&] { return i < m_rows && j < m_cols; },
                "Index out of bounds in Matrix::set");
        data[i * m_cols + j] = value;
    }

private:
    size_t m_rows, m_cols;
    std::vector<double> data { m_rows * m_cols };
};
```

此示例说明了 lambda 表达式如何封装条件并将其求值推迟到运行时，从而与 C++ 类型系统清晰集成，同时促进代码复用。

C++ 中的按契约设计远不止是一种防御性编程范式；它是一种将正确性嵌入应用程序架构核心的系统化方法。通过建立清晰的合约，开发人员可以隔离错误状态、便于调试，并提高大型复杂代码库的可维护性。利用编译时检查和运行时断言，并将这些技术与 RAII 和 lambda 表达式等现代 C++ 惯用法相结合，专家程序员可以实现高完整性系统所必需的可靠性和模块化水平。

## 第 2 章
设计模式基础

本章探讨设计模式的本质，详细介绍其历史、分类及其在解决常见设计挑战中的作用。它解释了模式的识别和应用，强调其在现代软件开发中的重要性。通过理解模式模板和术语，读者将获得有效使用设计模式的能力，从而提升软件的灵活性和可维护性。

### 2.1 理解设计模式

设计模式构成了一套形式化的解决方案，用于解决面向对象设计中反复出现的问题。这些模式并非直接的实现，而是规定解决一类设计问题结构的模板。其本质在于封装与学科共同发展的最佳实践和经过验证的技术。对于高级程序员来说，设计模式不仅减少了与重复设计挑战相关的认知负荷，还强制实施一种固有支持可扩展性、可维护性和灵活性的模块化架构。

从本质上讲，设计模式通过详细说明组件之间的角色、职责和相互关系，为反复出现的架构问题提供了一个抽象层。在大型系统中，必须精心平衡耦合度和内聚度，采用设计模式通过为交互对象规定一份文档完善的合约来降低熵。该合约可能指 Strategy 或 Observer 模式中体现的行为，Composite 或 Proxy 模式中体现的结构组织，甚至 Factory 或 Singleton 模式中体现的创建机制。每个模式都将数十年的设计专业知识浓缩为一份蓝图，促进经验丰富的开发人员之间保持一致的编码实践。

设计模式哲学的核心是关注点分离。通过将反复出现的问题隔离在其特定上下文中，模式解耦系统，使得一个组件的修改不必导致另一个组件的更改。因此，采用设计模式体现了 SOLID 等既定原则，特别是开闭原则和依赖倒置原则。在实际应用中，模式有助于减轻紧耦合、冗余代码重复和架构不灵活等常见陷阱。例如，在需要调制运行时行为的系统中，可以利用 Strategy 模式动态委托不同的算法，而不影响客户端代码。

请考虑以下演示 Strategy 模式的 C++ 示例。该代码将算法选择封装在上下文中，允许在运行时无缝切换算法策略：

```
#include <iostream>
#include <memory>

// Abstract Strategy Interface
class Strategy {
public:
virtual ~Strategy() = default;
virtual void execute(int data) = 0;
};

// Concrete Strategy A
class ConcreteStrategyA : public Strategy {
public:
void execute(int data) override {
std::cout << "ConcreteStrategyA processing " << data << std::endl;
}
};

// Concrete Strategy B
class ConcreteStrategyB : public Strategy {
public:
void execute(int data) override {
std::cout << "ConcreteStrategyB processing " << data << std::endl;
}
};

class Context {
std::unique_ptr<Strategy> strategy;
public:
explicit Context(std::unique_ptr<Strategy> strat) : strategy(std::move(strat)
void setStrategy(std::unique_ptr<Strategy> strat) {
strategy = std::move(strat);
}
void performOperation(int data) {
strategy->execute(data);
}
};

int main() {
Context context(std::make_unique<ConcreteStrategyA>());
context.performOperation(10);
context.setStrategy(std::make_unique<ConcreteStrategyB>());
context.performOperation(20);
return 0;
}
```

此代码说明了算法行为如何与客户端职责解耦。Context 类通过将执行委托给 Strategy 对象来隔离决策制定。高级用户可以通过引入 lambda 表达式等现代 C++ 特性，甚至是编译掉运行时开销的基于策略的设计，进一步优化此类实现。这些实现的演进——从通过虚函数实现的运行时多态到使用模板实现的编译时多态——证明了设计模式可以在不牺牲设计清晰度的前提下，适应性能增强的需求。

另一种高级技术涉及使用奇异递归模板模式（CRTP），它提供了一种静态多态机制。CRTP 可以应用于实现设计模式，而无需承担虚函数调用固有的运行时开销。请考虑以下在设计模式上下文中演示 CRTP 的代码片段：

```
// CRTP Base Class Template
template <typename Derived>
class Base {
public:
    void invoke() {
        static_cast<Derived*>(this)->implementation();
    }
};

class DerivedPattern : public Base<DerivedPattern> {
public:
    void implementation() {
        // Implement pattern-specific behavior here
    }
};

int main() {
    DerivedPattern dp;
    dp.invoke();
    return 0;
}
```

在此，Base 类模板利用编译时多态，确保调用解析到正确的实现，而无需承担虚函数分派的开销。此

