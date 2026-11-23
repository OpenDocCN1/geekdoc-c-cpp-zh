
instances but only one state. The term *singleton* implies that there is exactly one instance of the class. The monostate design pattern is not further discussed in this section.

The second approach uses access control levels to regulate the creation and access of one single instance of a class. This is a true singleton and illustrated with the example of a Logger class, providing similar features as the strategy-based Logger discussed earlier in this chapter.

To build a true singleton in C++, you can use the access control mechanisms as well as the `static` keyword. An actual Logger instance exists at run time, and the class enforces that only one instance is ever instantiated. Clients can always get a hold of that single instance through a `static` member function called `instance()`. The class definition looks like this:

```
export class Logger final
{
    public:
    enum class LogLevel { Debug, Info, Error };

    // Sets the name of the log file.
    // Note: needs to be called before the first call to instance()!
    static void setLogFilename(std::string firstFilename);

    // Returns a reference to the singleton Logger object.
    static Logger& instance();

    // Prevent copy/move construction.
    Logger(const Logger&) = delete;
    Logger(Logger&&) = delete;

    // Prevent copy/move assignment operations.
    Logger& operator=(const Logger&) = delete;
    Logger& operator=(Logger&&) = delete;

    // Sets the log level.
    void setLogLevel(LogLevel level);

    // Logs a single message at the given log level.
    void log(std::string_view message, LogLevel logLevel);

    private:
    // Private constructor and destructor.
    Logger();
    ~Logger();

    // Converts a log level to a human-readable string.
    std::string_view getLogLevelString(LogLevel level) const;

    static inline std::string m_logFilename;
    static std::ofstream m_outputStream;
    LogLevel m_logLevel { LogLevel::Error };
};
```

This implementation is based on Scott Meyers' singleton pattern. This means that the `instance()` member function contains a local `static` instance of the `Logger` class. C++ guarantees that this local `static` instance is initialized in a thread-safe fashion, so you don't need any manual thread synchronization in this version of the singleton pattern. These are called *magic statics* or *thread-safe static local variables*. Note that only the initialization is thread-safe. If multiple threads are going to call member functions on the Logger class, then you should make the Logger member functions themselves thread safe as well. See Chapter 27, “Multithreaded Programming with C++,” for a detailed discussion on synchronization mechanisms to make a class thread-safe.

The implementation of the Logger class is straightforward. Once the log file has been opened, each log message is written to it with a timestamp and the log level prepended, and then flushed to disk. The constructor and destructor are called automatically when the static instance of the Logger class in the instance() member function is created and destroyed. Because the constructor and destructor are private, no external code can create or delete a Logger.

Here are the implementations of the setLogFilename() and instance() member functions and the constructor and destructor. The other member functions have the same implementations as in the strategy-based logger example earlier in this chapter.

```
void Logger::setLogFilename(std::string logFilename)
{   m_logFilename = std::move(logFilename);   }

Logger& Logger::instance()
{
    static Logger instance;   // Thread-safe static local variable.
    return instance;
}
```

```
Logger::Logger()
{
    m_outputStream.open(m_logFilename, std::ios_base::app);
    if (!m_outputStream.good())
    {   throw std::runtime_error( "Unable to initialize the Logger" );   }
    println(m_outputStream, "{}; Logger started.", std::chrono::system_clock::now());
}
```

```
Logger::~Logger()
{   println(m_outputStream, "{}; Logger stopped.", std::chrono::system_clock::now());   }
```

## Using a Singleton

The singleton Logger class can be tested as follows:

```
// Set the log filename before the first call to instance().
Logger::setLogFilename("log.out");
Logger::setLevel(Logger::LogLevel::Debug);
Logger::instance().setLogLevel(Logger::LogLevel::Debug);
// Log some messages.
Logger::instance().log("Test message", Logger::LogLevel::Debug);
// Set log level to Error.
Logger::instance().setLogLevel(Logger::LogLevel::Error);
// Now that the log level is set to Error, logging a Debug
// message will be ignored.
Logger::instance().log("A debug message", Logger::LogLevel::Debug);
```

After executing, the file log.out contains the following lines:

```
2023-08-12 17:36:15.1370238: Logger started.
2023-08-12 17:36:15.1372522: [DEBUG] Test message
2023-08-12 17:36:15.1373057: Logger stopped.
```

## SUMMARY

This chapter has given you just a taste of how patterns can help you organize object-oriented concepts into high-level designs. A lot of design patterns are cataloged and discussed on Wikipedia (en.wikipedia.org/wiki/Software_design_pattern). It's easy to get lost with the sheer number of available patterns. I recommend that you concentrate on a few patterns that interest you and slowly build up your arsenal of patterns.

I would like to conclude this chapter with the following quote, which expresses the reason why we use use patterns.

> > The use of [design patterns] provides us in our daily lives with decisive speed advantages for understanding complex structures. This is also why patterns found their way into software development years ago.... Consistently applied patterns help us deal with the complexity of source code.

CAROLA LILIENTHAL, SOFTWARE ARCHITECTURE METRICS, O'REILLY MEDIA

## EXERCISES

By solving the following exercises, you can practice the material discussed in this chapter. Solutions to all exercises are available with the code download on the book's website at www.wiley.com/go/proc++6e. However, if you are stuck on an exercise, first reread parts of this chapter to try to find an answer yourself before looking at the solution from the website.

The concept of the exercises for this chapter is different compared to other chapters. The following exercises briefly introduce new patterns and ask you to do research into those patterns to learn more about them.

**Exercise 33-1:** Although this chapter discussed a nice selection of patterns, there are of course many more patterns available. One such pattern is the command pattern. It encapsulates an operation or operations in an object. One major use case of this pattern is to implement undoable operations. Use one of the patterns-related references in Appendix B, "Annotated Bibliography," to research and learn about the command pattern, or, alternatively, start from the Wikipedia article, en.wikipedia.org/wiki/Software_design_pattern, to start your research.

**Exercise 33-2:** Another pattern is the facade pattern. With this pattern, you provide an easy-to-use higher-level interface to hide the complexity of a subsystem. This makes the subsystem easier to use. Research the facade pattern to learn more about it.

**Exercise 33-3:** With the *prototype pattern*, you specify different kinds of objects that can be created by constructing prototypical instances of those objects. These prototypical instances are usually registered in some kind of registry. A client can then ask the registry for the prototype of a specific kind of object and subsequently clone the prototype for further use. Research the prototype pattern to learn more about it.

**Exercise 33-4:** The *mediator pattern* is used to control the interactions between a set of objects. It advocates loose coupling between the different subsystems in play. Research the mediator pattern to learn more about it.

## Developing Cross-Platform and Cross-Language Applications

### WHAT'S IN THIS CHAPTER?

- How to write code that runs on multiple platforms
- How to mix different programming languages together

### WILEY.COM DOWNLOADS FOR THIS CHAPTER

Please note that all the code examples for this chapter are available as part of the chapter's code download on this book's website at www.wiley.com/go/proc++6e on the Download Code tab.

C++ programs can be compiled to run on a variety of computing platforms, and the language has been rigorously defined to ensure that programming in C++ for one platform is similar to programming in C++ for another. Yet, despite the standardization of the language, platform differences eventually come into play when writing professional-quality programs in C++. Even when development is limited to a particular platform, small differences in compilers can elicit major headaches. This chapter examines the necessary complication of programming in a world with multiple platforms and multiple programming languages.

The first part of this chapter surveys the platform-related issues that C++ programmers encounter. A platform is the collection of all the details that make up your development and/or run-time system. For example, your platform may be the Microsoft Visual C++ 2022 compiler running on Windows 11 on an Intel Core i7 processor. Alternatively, your platform might be the GCC 13.2 compiler running on Linux on a PowerPC processor. Both of these platforms are able to compile and run C++ programs, but there are significant differences between them.
