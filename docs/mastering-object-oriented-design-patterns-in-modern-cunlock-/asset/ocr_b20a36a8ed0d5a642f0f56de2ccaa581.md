```
```cpp
virtual ~Logger() noexcept = default;
virtual void log(const std::string& message) const = 0;
};

class ConsoleLogger : public Logger {
public:
    void log(const std::string& message) const override {
        std::cout << message << "\n";
    }
};

class Application {
private:
    std::shared_ptr<Logger> logger_;

public:
    explicit Application(std::shared_ptr<Logger> logger)
        : logger_(std::move(logger)) {}

    void run() {
        logger_->log("Application is running");
    }
};

int main() {
    // Dependency injection provides testability and flexibility.
    std::shared_ptr<Logger> logger = std::make_shared<ConsoleLogger>();
    Application app(logger);
    app.run();
    return 0;
}
```
```

This approach not only decouples the logging functionality from the application logic but also facilitates unit testing by enabling a mock or stub implementation to be injected in lieu of a concrete logging class.

Furthermore, efficient pattern implementation benefits from leveraging compile-time metaprogramming techniques to eliminate runtime overhead. Modern C++ provides mechanisms such as constexpr and template metaprogramming, which can enhance design patterns by moving computations to compile time. For instance, in scenarios where type-safe dispatch is required, compile-time polymorphism via CRTP (Curiously Recurring