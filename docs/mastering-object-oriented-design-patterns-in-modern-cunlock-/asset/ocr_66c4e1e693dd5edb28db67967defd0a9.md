only reduces coupling but also facilitates dependency injection, an advanced technique which can be integrated with the Factory Method Pattern to enable further decoupling and improved testability.

Advanced implementations may integrate runtime configuration parameters or use compile-time techniques to reduce performance overhead. For instance, template-based approaches and lambda expressions can be employed to create hybrid factory mechanisms that resolve product types at compile time while still retaining the benefits of runtime polymorphism. The use of std::function objects enables runtime registration of creation routines by mapping string identifiers or enumeration values to corresponding factory functions. Such a mechanism proves highly beneficial when the system must support extensible plugins or dynamically loadable modules.

```
#include <unordered_map>
#include <functional>
#include <string>
```

```
class AbstractProduct {
public:
    virtual ~AbstractProduct() = default;
    virtual void performTask() = 0;
};
```

```
class ConcreteProductX : public AbstractProduct {
public:
    void performTask() override {
        // Implementation details specific to ConcreteProductX.
    }
};
```

```
class ConcreteProductY : public AbstractProduct {
public:
    void performTask() override {
        // Implementation details specific to ConcreteProductY.
    }
};
```

```
class ProductFactory {
public:
    using CreatorFunc = std::function<std::unique_ptr<AbstractProduct>()>;
```