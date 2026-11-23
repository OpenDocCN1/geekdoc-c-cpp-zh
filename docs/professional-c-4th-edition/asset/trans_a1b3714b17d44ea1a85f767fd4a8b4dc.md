

单例模式非常适合日志记录器，因为，尽管日志记录器可能在许多不同的上下文中用于许多不同的目的，但从概念上讲，它是一个单一实例。将日志记录器类实现为单例也使其更易于使用，因为你永远不需要担心哪个日志记录器是当前的，或者如何获取当前日志记录器；只有一个，所以这根本不是问题！

## 单例的实现

在 C++ 中实现单例行为有两种基本方法。第一种方法是使用仅包含静态方法的类。这样的类无需实例化，可从任何地方访问。这种方法的问题是它缺乏内置的构造和销毁机制。然而，从技术上讲，使用全静态方法的类并不真正是单例：它是一个 *无物类*（nothington）或 *静态类*，为了创造新术语。术语 *单例* 意味着该类恰好有一个实例。如果所有方法都是静态的且类从未被实例化，你就不能再称其为单例了。因此，本节不再进一步讨论此方法。

第二种方法使用访问控制级别来规范类的单个实例的创建和访问。这是一个真正的单例，并通过一个简单的 `Logger` 类的示例进一步讨论，该类提供以下功能：

- 它可以记录单个字符串或字符串向量。
- 每条日志消息都有一个关联的日志级别，该级别作为前缀添加到日志消息中。
- 日志记录器可以设置为仅记录特定日志级别的消息。
- 每条已记录的消息都会被刷新到磁盘，以便立即出现在文件中。

在 C++ 中构建真正的单例时，可以使用访问控制机制以及 `static` 关键字。运行时存在一个实际的 `Logger` 对象，类强制只能实例化一个对象。客户端始终可以通过名为 `instance()` 的静态方法获取该对象。类定义如下：

```
// Definition of a singleton logger class.
class Logger final
{
public:
    enum class LogLevel {
        Error,
        Info,
        Debug
    };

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

// Logs a vector of messages at the given log level.
void log(std::vector<std::string>& messages,
         LogLevel logLevel);

private:
    // Private constructor and destructor.
    Logger();
    ~Logger();

    // Converts a log level to a human readable string.
    // std::string_view getLogLevelString(LogLevel level) const;

    static const char* const kLogFileName;
    std::ofstream mOutputStream;
    LogLevel mLogLevel = LogLevel::Error;
};
```

此实现基于 Scott Meyers 的单例模式。这意味着 instance() 方法包含 Logger 类的一个局部静态实例。C++ 保证此局部静态实例以线程安全的方式初始化，因此在这个版本的单例模式中不需要任何手动线程同步。这些被称为魔法静态。请注意，只有初始化是线程安全的！如果多个线程将调用 Logger 类的方法，则还应使 Logger 方法本身线程安全。有关使线程安全的同步机制的详细讨论，请参见第 23 章。

Logger 类的实现相当简单。一旦打开日志文件，每条日志消息都会以日志级别作为前缀写入其中。当 instance() 方法中 Logger 类的静态实例被创建和销毁时，构造函数和析构函数会自动调用。因为构造函数和析构函数是私有的，所以没有外部代码可以创建或删除 Logger。以下是实现：

```
#include "Logger.h"
#include <stdexcept>

using namespace std;

const char* const Logger::kLogFileName = "log.out"; //*/

Logger& Logger::instance()
{
    static Logger instance;
    return instance;
}
```

```
Logger::Logger()
{
    mOutputStream.open(kLogFileName, ios_base::app);
    if (!mOutputStream.good()) {
        throw runtime_error("Unable to initialize the Logger!");
    }
}
```

```
Logger::~Logger()
{
    mOutputStream << "Logger shutting down." << endl;
    mOutputStream.close();
}
```

```
void Logger::setLogLevel(LogLevel level)
{
    mLogLevel = level;
}
```

```
string_view Logger::getLogLevelString(LogLevel level) const
{
    switch (level) {
    case LogLevel::Error:
        return "ERROR";
    case LogLevel::Info:
        return "INFO";
    case LogLevel::Debug:
        return "DEBUG";
    }
    throw runtime_error("Invalid log level.");
}
```

```
void Logger::log(string_view message, LogLevel logLevel)
{
    if (mLogLevel < logLevel) {
        return;
    }

    mOutputStream << getLogLevelString(logLevel).data()
        << ": " << message << endl;
}
```

```
void Logger::log(const vector<string>& messages, LogLevel logLevel)
{
    if (mLogLevel < logLevel) {
        return;
    }

    for (const auto& message : messages) {
        log(message, logLevel);
    }
}
```

如果编译器支持在第 9 章中介绍的 C++17 内联变量，则可以从源文件中删除标记为 //*/ 的行，而是直接在类定义中将其定义为内联变量，如下所示：

```
class Logger final
{
    // Omitted for brevity
    static inline const char* const kLogFileName = "log.out";
};
```

> 注意 为专注于实际的单例模式，此实现使用硬编码的文件名。当然，在生产质量的软件中，此文件名应由用户可配置，并且不应使用相对路径，而应使用完全限定路径，例如，通过检索操作系统的临时目录。

## 使用单例

单例 Logger 类可以按如下方式测试：

```
// Set log level to Debug.
Logger::instance().setLogLevel(Logger::LogLevel::Debug);
// Log some messages.
Logger::instance().log("test message", Logger::LogLevel::Debug);
vector<string> items = {"item1", "item2"};
Logger::instance().log(items, Logger::LogLevel::Error);
// Set log level to Error.
Logger::instance().setLogLevel(Logger::LogLevel::Error);
// Now that the log level is set to Error, logging a Debug
// message will be ignored.
Logger::instance().log("A debug message", Logger::LogLevel::Debug);
```

执行后，文件 log.out 包含以下行：

```
DEBUG: test message
ERROR: item1
ERROR: item2
Logger shutting down.
```

## 抽象工厂模式

现实生活中的工厂构建有形对象，例如桌子或汽车。同样，面向对象编程中的工厂构建对象。当在程序中使用工厂时，想要创建特定对象的代码部分会向工厂请求对象的实例，而不是自己调用对象构造函数。例如，室内装饰程序可能有一个 FurnitureFactory 对象。当代码部分需要一件家具（例如桌子）时，它会调用 FurnitureFactory 对象的 createTable() 方法，该方法将返回一个新表。

乍一看，工厂似乎会导致设计复杂且没有明显好处。看起来你只是给程序增加了另一层复杂性。与其在 FurnitureFactory 上调用 createTable()，不如直接创建一个新的 Table 对象。然而，工厂实际上非常有用。与其在整个程序中创建各种对象，不如为特定领域集中对象创建。

工厂的另一个好处是，你可以将它们与类层次结构一起使用，在不知道确切类的情况下构建对象。如下一个示例所示，工厂可以与类层次结构并行运行。这并不意味着它们必须与类层次结构并行。工厂也可以只是创建任意数量的具体类型。

使用工厂的另一个原因是，你对象的创建可能需要工厂拥有的某些信息、状态、资源等。如果创建对象需要按正确顺序执行一系列复杂步骤，或者所有创建的对象都需要以正确方式链接到其他对象，也可以使用工厂，等等。

主要好处之一是工厂抽象了对象创建过程；使用依赖注入，你可以轻松在程序中替换不同的工厂。正如你可以对创建的对象使用多态一样，你也可以对工厂使用多态。以下示例演示了这一点。

## 示例：汽车工厂模拟

在现实世界中，当你谈论驾驶汽车时，可以不提及具体的汽车类型。你可能在讨论丰田或福特。这无关紧要，因为丰田和福特都可以驾驶。现在，假设你想要一辆新车。那么你需要指定你想要丰田还是福特，对吗？不一定。你可以只说“我想要一辆车”，然后根据你所在的位置，你会得到一辆特定的汽车。如果你在丰田工厂说“我想要一辆车”，很可能你会得到一辆丰田。（或者你会被逮捕，取决于你怎么问。）如果你在福特工厂说“我想要一辆车”，你会得到一辆福特。

相同的概念适用于 C++ 编程。第一个概念，即可驾驶的通用汽车，并不新鲜；这是标准多态，在第 5 章中描述。你可以编写一个抽象 Car 类，定义一个虚拟 drive() 方法。丰田和福特都可以是 Car 类的派生类，如图 29-2 所示。

你的程序可以驾驶汽车，而不需要知道它们到底是丰田还是福特。然而，使用标准面向对象编程时，你需要指定丰田或福特的唯一地方是在创建汽车时。在这里，你需要调用其中一个的构造函数。你不能只说“我想要一辆车”。然而，假设你还有一个汽车工厂的并行类层次结构。CarFactory 基类可以定义一个虚拟 requestCar() 方法。ToyotaFactory 和 FordFactory 派生类将重写 requestCar() 方法来构建丰田或福特。图 29-3 显示了 CarFactory 层次结构。

