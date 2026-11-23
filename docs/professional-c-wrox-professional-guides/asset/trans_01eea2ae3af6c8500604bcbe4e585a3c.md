

```
Logger::instance().log("test message", Logger::kLogLevelDebug);
vector<string> items = {"item1", "item2"};
Logger::instance().log(items, Logger::kLogLevelError);
```

来自 SingletonLogger/TestTrueSingletonLogger.cpp 的代码片段

两个程序具有相同的功能。执行后，文件 log.out 应包含以下行：

```
DEBUG: test message
ERROR: item1
ERROR: item2
```

## 单例与多线程

上一节中单例模式的实现存在一些问题。第一个问题涉及文件静态依赖。C++ 标准未定义跨翻译单元的静态变量初始化顺序。因此，可能会出现某些代码在单例类构造之前访问它的情况，这会导致难以追踪的未定义行为。第二个问题是，静态对象的销毁不保证按照你期望的顺序进行。

可以通过将静态实例移动到 instance() 方法中来解决这些问题，如下所示：

```
Logger& Logger::instance()
{
    static Logger sInstance;
    return sInstance;
}
```

然而，此方案在多线程场景下不安全，因为新的 instance() 方法中的两行代码之间可能存在竞争条件。为修复此竞争条件，以下实现使用指向类单一实例的静态 pInstance 指针。该静态指针将在使用互斥量进行线程同步的线程安全代码块中初始化。拷贝构造函数和赋值运算符被声明为私有。清理类的原因将在本节后面讨论。

```
#include <iostream>
#include <fstream>
#include <vector>
#include <string>
#include <mutex>
// Definition of a multithread safe singleton logger class
class Logger
{
public:
    static const std::string kLogLevelDebug;
    static const std::string kLogLevelInfo;
    static const std::string kLogLevelError;
    // Returns a reference to the singleton Logger object
    static Logger& instance();
    // Logs a single message at the given log level
    void log(const std::string& inMessage,
             const std::string& inLogLevel);
    // Logs a vector of messages at the given log level
    void log(const std::vector<string>& inMessages,
             const std::string& inLogLevel);
protected:
    // Static variable for the one-and-only instance
    static Logger* pInstance;
    // Constant for the filename
    static char const* const kLogFileName;
    // Data member for the output stream
    ofstream* outputStream;
    // Embedded class to make sure the single Logger
    // instance gets deleted on program shutdown.
    friend class Cleanup;
    class Cleanup
    {
    public:
        ~Cleanup();
    };
    // Logs message. The thread should own a lock on sMutex
    // before calling this function.
    void logHelper(const std::string& inMessage,
                   const std::string& inLogLevel);
private:
    Logger();
    virtual ~Logger();
    Logger(const Logger&);
    Logger& operator=(const Logger&);
    static std::mutex sMutex;
};
```

来自 ThreadSafeLogger/Logger.h 的代码片段

新实现如下：

```
#include <stdexcept>
#include "Logger.h"
using namespace std;
const string Logger::kLogLevelDebug = "DEBUG";
const string Logger::kLogLevelInfo = "INFO";
const string Logger::kLogLevelError = "ERROR";
const char* const Logger::kLogFileName = "log.out";
Logger* Logger::pInstance = nullptr;
mutex Logger::sMutex;
Logger& Logger::instance()
{
    static Cleanup cleanup;
    lock_guard<mutex> guard(sMutex);
    if (pInstance == nullptr)
    {
        pInstance = new Logger();
        return *pInstance;
    }
}
Logger::Cleanup::~Cleanup()
{
    lock_guard<mutex> guard(Logger::sMutex);
    delete Logger::pInstance;
    Logger::pInstance = nullptr;
}
Logger::~Logger()
{
    mOutputStream.close();
}
Logger::Logger()
{
    mOutputStream.open(kLogFileName, ios_base::app);
    if (!mOutputStream.good())
    {
        throw runtime_error("Unable to initialize the Logger!");
    }
}
void Logger::log(const string& inMessage, const string& inLogLevel)
{
    lock_guard<mutex> guard(sMutex);
    logHelper(inMessage, inLogLevel);
}
void Logger::log(const vector<string>& inMessages, const string& inLogLevel)
{
    lock_guard<mutex> guard(sMutex);
    for (size_t i = 0; i < inMessages.size(); i++)
    {
        logHelper(inMessages[i], inLogLevel);
    }
}
void Logger::logHelper(const std::string& inMessage,
                       const std::string& inLogLevel)
{
    mOutputStream << inLogLevel << ": " << inMessage << endl;
}
```

来自 ThreadSafeLogger/Logger.cpp 的代码片段

Cleanup 类的存在是为了确保在程序关闭时正确删除单一的 Logger 实例。之所以需要这样做，是因为该实现使用 new 运算符在受互斥量保护的代码块中动态分配 Logger 实例。Cleanup 类的静态实例将在首次调用 instance() 方法时创建。当程序终止时，C++ 运行时将销毁此静态 Cleanup 实例，这将触发 Logger 对象的删除以及对 Logger 析构函数的调用以关闭文件。

> 此版本使用 C++11 线程库中的 lock_guard 和 mutex 类（在第 22 章中讨论）。如果你不支持此 C++11 线程库，可以将其替换为平台上可用的任何其他 lock_guard 和 mutex 类型。

## 工厂模式

现实生活中的工厂构建有形对象，例如桌子或汽车。同样，面向对象编程中的工厂也构建对象。在程序中使用工厂时，想要创建特定对象的代码部分会向工厂请求对象的实例，而不是直接调用对象构造函数。例如，一个室内装饰程序可能有一个 FurnitureFactory 对象。当代码部分需要一件家具（例如桌子）时，它会调用 FurnitureFactory 对象的 createTable() 方法，该方法将返回一个新桌子。

乍一看，工厂似乎会导致设计复杂且没有明显好处。看起来你只是给程序增加了另一层复杂性。你可以直接创建一个新的 Table 对象，而不是在 FurnitureFactory 上调用 createTable()。然而，工厂实际上非常有用。与其在程序各处创建各种对象，不如为特定领域集中对象创建。这种本地化通常是对现实世界中对象创建的更好模型。

工厂的另一个好处是，你可以沿着相似的类层次结构使用它们来构建对象，而无需知道其确切类。如下示例所示，工厂可以与类层次结构并行运行。

主要好处是工厂抽象了对象创建过程；你可以轻松在程序中替换不同的工厂。正如你可以对创建的对象使用多态一样，你也可以对工厂使用多态。以下示例演示了这一点。

## 示例：汽车工厂模拟

在现实世界中，当你谈论驾驶汽车时，可以不提及具体的汽车类型。你可能在讨论一辆丰田或福特。这无关紧要，因为丰田和福特都是可驾驶的。现在，假设你想要一辆新车。你不需要指定你想要丰田还是福特，对吧？并非总是如此。你可以直接说“我想要一辆车”，然后根据你所在的位置，你会得到一辆特定的汽车。如果你在丰田工厂说“我想要一辆车”，很可能你会得到一辆丰田。（或者你会被逮捕，这取决于你怎么说。）如果你在福特工厂说“我想要一辆车”，你会得到一辆福特。

相同的概念也适用于 C++ 编程。第一个概念，即可驾驶的通用汽车，并不新鲜；这是第 3 章中描述的标准多态。你可以编写一个抽象的 Car 类，定义 drive() 方法。丰田和福特都可以是 Car 类的子类，如图 29-2 所示。

![](img/54b594caaf7430c479dc1b5dd490a4e6_1026_0.png)

你的程序可以驾驶汽车，而不需要知道它们到底是丰田还是福特。然而，使用标准面向对象编程时，唯一需要指定丰田或福特的地方是在创建汽车时。在这里，你需要调用其中一个的构造函数。你不能直接说“我想要一辆车”。然而，假设你还有一个汽车工厂的并行类层次结构。CarFactory 超类可以定义一个虚拟 buildCar() 方法。ToyotaFactory 和 FordFactory 子类将重写 buildCar() 方法来构建丰田或福特。图 29-3 显示了 CarFactory 层次结构。

![](img/54b594caaf7430c479dc1b5dd490a4e6_1026_1.png)

