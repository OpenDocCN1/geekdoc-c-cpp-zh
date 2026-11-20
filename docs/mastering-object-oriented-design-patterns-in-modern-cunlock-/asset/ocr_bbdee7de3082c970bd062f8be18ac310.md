interacting components.

Another common anti-pattern arises from a **misuse of inheritance**. Overusing inheritance, especially when used to share code rather than to express a clear polymorphic relationship, results in brittle hierarchies and tight coupling between classes. Overly deep inheritance trees and inappropriate use of multiple inheritance often hide design flaws and complicate maintenance. For example, a class hierarchy might evolve by incrementally adding subclasses to reuse code, leading to a situation where changes in a base class propagate unintended side effects in derived classes. Consider the following flawed design:

```
class Base {
public:
    virtual void process() { /* base implementation */ }
};
```

```
class DerivedA : public Base {
public:
    void process() override { /* extended behavior */ }
};
```

```
class DerivedB : public Base {
public:
    void process() override { /* alternative behavior */ }
};
```

// Later, a change to Base::process affects all derived classes.

A more robust approach is to favor composition over inheritance. By encapsulating behavior within dedicated classes and favoring interfaces or abstract base classes where truly polymorphic behavior is needed, one can decouple system components, enhance reusability, and reduce the risk of unintended dependencies:

```
class IProcessor {
public:
    virtual ~IProcessor() noexcept = default;
    virtual void process() = 0;
};
```

```
class ProcessorImpl {
public:
    void process() { /* shared behavior */ }
};
```