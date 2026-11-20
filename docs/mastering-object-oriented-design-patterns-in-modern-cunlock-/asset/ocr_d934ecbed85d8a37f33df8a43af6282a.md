```
};
// Concrete Implementor B
class ConcreteImplementationB : public Implementation {
public:
    void operationImpl() const override {
        std::cout << "ConcreteImplementationB: Alternative operation implement
    }
};
```

```
// Abstraction interface
class Abstraction {
protected:
    std::unique_ptr<Implementation> impl;
public:
    Abstraction(std::unique_ptr<Implementation> implPtr)
        : impl(std::move(implPtr)) { }

    virtual void operation() const {
        impl->operationImpl();
    }

    virtual ~Abstraction() = default;
};
```

```
// Extended Abstraction with potentially higher-level operations
class RefinedAbstraction : public Abstraction {
public:
    using Abstraction::Abstraction;

    void operation() const override {
        std::cout << "RefinedAbstraction: Delegating operation to implementor.
        impl->operationImpl();
    }
};
```

```
int main() {
    std::unique_ptr<Abstraction> absA =
        std::make_unique<RefinedAbstraction>(std::make_unique<ConcreteImplemen
    std::unique_ptr<Abstraction> absB =
        std::make_unique<RefinedAbstraction>(std::make_unique<ConcreteImplemen
```