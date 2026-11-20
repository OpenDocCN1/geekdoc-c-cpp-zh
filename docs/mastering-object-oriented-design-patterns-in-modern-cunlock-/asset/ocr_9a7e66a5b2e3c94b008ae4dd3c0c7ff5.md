```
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
```