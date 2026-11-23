```
unique_ptr<Foo> Foo::create()
{
    return make_unique<FooImpl>();
}
```

Any client code that needs a Foo instance can create one as follows:

```
auto fooInstance = Foo::create();
fooInstance->bar();
```

# THE ADAPTER PATTERN

Sometimes, the abstraction given by a class doesn't suit the current design and can't be changed. In this case, you can build an adapter class. The adapter provides the abstraction that the rest of the code uses and serves as the link between the desired abstraction and the actual underlying code. There are two main use cases:

+   Implementing a certain interface by reusing some existing implementation. In this use case, the adapter typically creates an instance of the implementation behind the scenes.

+   Allowing existing functionality to be used through a new interface. In this use case, the constructor of the adapter typically receives an instance of the underlying object in its constructor.

Chapter 18, “Standard Library Containers,” discusses how the Standard Library uses the adapter pattern to implement containers like stack and queue in terms of other containers, such as deque and list.

# Example: Adapting a Logger Class

For this adapter pattern example, let’s assume a very basic Logger class. Here is the interface and class definition:

```
// Definition of a logger interface.
export class ILogger
{
public:
    virtual ~ILogger() = default; // Always a virtual destructor!
    enum class LogLevel { Debug, Info, Error };
    // Logs a single message at the given log level.
    virtual void log(LogLevel level, const std::string& message) = 0;
};

// Concrete implementation of ILogger.
export class Logger : public ILogger
{
public:
    Logger();
    void log(LogLevel level, const std::string& message) override;
private:
    // Converts a log level to a human readable string.
    std::string_view getLogLevelString(LogLevel level) const;
};
```