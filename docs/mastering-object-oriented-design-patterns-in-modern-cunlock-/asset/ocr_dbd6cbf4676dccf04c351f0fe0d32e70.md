```
std::cout << "Data: " << data_ << "\nNumbers: ";
for (const auto& num : numbers_) {
    std::cout << num << ' ';
}
std::cout << std::endl;
};

```

```
private:
std::string data_;
std::vector<int> numbers_;
};

```

In the example above, ConcretePrototype provides a clone method that leverages the copy constructor to perform a deep copy of its members. The use of `std::unique_ptr` ensures that ownership of the new object is properly managed, aligning with RAII principles and preventing memory leaks. Advanced users must carefully design the copy constructors to account for non-trivial internal structures, especially when resource ownership is shared among multiple objects.

A common advanced technique is to implement a Prototype Registry, which acts as a repository for taken prototypes. This registry allows the system to dynamically select a prototype and clone it on demand. The Prototype Registry is particularly powerful in applications requiring runtime flexibility, such as editors, simulation systems, or plugin architectures where objects are defined by external configuration or user input.

```
#include <unordered_map>
#include <string>

```

```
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

```