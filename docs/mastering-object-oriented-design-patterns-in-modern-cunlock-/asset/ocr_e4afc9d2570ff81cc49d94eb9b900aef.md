computationally expensive, highly configurable, or subject to dynamic variations that complicate the direct construction process. The pattern emphasizes the use of a prototypical instance that is replicated via a cloning operation, ensuring that the new object is an exact copy of the original, with potential modifications as required.

In modern C++, the implementation of the Prototype Pattern leverages polymorphism, smart pointer semantics, and deep-copy techniques to manage complex object graphs efficiently. The general contract for a prototype is defined by a cloning interface, usually a virtual member function, that returns a pointer or a smart pointer to a new object. Essential to an effective Prototype implementation is the differentiation between shallow and deep copies. A shallow copy duplicates the immediate member values, potentially sharing underlying resources, whereas a deep copy recursively duplicates all owned objects, ensuring complete independence between the original and the copy.

```
#include <memory>
#include <string>
#include <vector>
#include <iostream>
```

```
class Prototype {
public:
    virtual ~Prototype() = default;
    virtual std::unique_ptr<Prototype> clone() const = 0;
    virtual void print() const = 0;
};
```

```
class ConcretePrototype : public Prototype {
public:
    ConcretePrototype(std::string data, std::vector<int> numbers)
        : data_(std::move(data)), numbers_(std::move(numbers)) {}

    ConcretePrototype(const ConcretePrototype& other)
        : data_(other.data_), numbers_(other.numbers_) {
        // Custom deep copy logic if required, such as duplicating dynamically
    }
```

```
std::unique_ptr<Prototype> clone() const override {
    return std::make_unique<ConcretePrototype>(*this);
}
```

```
void print() const override {
```