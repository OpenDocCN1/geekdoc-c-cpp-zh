The Dependency Inversion Principle (DIP) stresses that high-level modules should not depend on low-level modules but rather on abstractions. In C++, this is often implemented by coding to interfaces rather than concrete implementations, thereby reducing inter-module dependency and enhancing testability. Dependency injection, facilitated by patterns such as constructor injection or service locators, is integral to this principle. Advanced developers often combine DIP with modern C++ constructs like std::function or lambda expressions to defer decisions until runtime or even compile time. An example demonstrating DIP through constructor injection is given here:

```
class IDataAccess {
public:
    virtual std::vector<int> fetch() const = 0;
    virtual ~IDataAccess() = default;
};
```

```
class DatabaseAccess : public IDataAccess {
public:
    std::vector<int> fetch() const override {
        // Fetch data from a database.
        return {10, 20, 30};
    }
};
```

```
class BusinessLogic {
public:
    BusinessLogic(std::unique_ptr<IDataAccess> dataAcc)
        : dataAccess(std::move(dataAcc)) {}

    void processData() {
        auto data = dataAccess->fetch();
        // Process the data.
        for (const auto& item : data) {
            std::cout << "Processing data: " << item << std::endl;
        }
    }

private:
    std::unique_ptr<IDataAccess> dataAccess;
};
```

```
int main() {
```