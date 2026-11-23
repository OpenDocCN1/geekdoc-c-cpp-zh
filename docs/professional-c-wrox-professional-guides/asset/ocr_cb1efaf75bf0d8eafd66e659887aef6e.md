```
Logger::instance().log("test message", Logger::kLogLevelDebug);
vector<string> items = ("item1", "item2");
Logger::instance().log(items, Logger::kLogLevelError);
```

Code snippet from SingletonLogger/TestTrueSingletonLogger.cpp

Both programs have the same functionality. After executing, the file log.out should contain the following lines:

```
DEBUG: test message
ERROR: item1
ERROR: item2
```

# Singletons and Multithreading

The implementation of the singleton pattern in the previous section has a few issues. The first problem has to do with file static dependencies. The C++ standard does not define the order of initialization of static variables across translation units. Because of this, it can happen that some code is accessing the singleton class before it has been constructed, which leads to undefined behavior that is difficult to track. A second problem is that destruction of static objects is not guaranteed to occur in the order that you desire.

These problems can be solved by moving the static instance into the instance() method as follows:

```
Logger& Logger::instance()
{
    static Logger sInstance;
    return sInstance;
}
```

However, this solution is not safe in a multithreaded scenario, because there can be a race condition between the two lines in the new instance() method. To fix this race condition, the following implementation uses a static pInstance pointer to the single instance of the class. This static pointer will be initialized within a thread-safe block of code using a mutex for thread synchronization. The copy constructor and assignment operator are declared as private. The reason for the cleanup class is discussed later in this section.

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
```