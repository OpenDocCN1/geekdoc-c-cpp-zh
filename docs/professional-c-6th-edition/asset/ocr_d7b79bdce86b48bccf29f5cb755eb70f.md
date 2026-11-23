# # Implementation of a Strategy-Based Logger

This implementation of a `Logger` class with the following features:

+   > It can log single strings.
+   > Each log message is prefixed with the current system time and an associated log level.
+   > The logger can be set up to only log messages above a certain log level.
+   > Every logged message is flushed to disk so that it will appear in the file immediately.

Let's first define the `ILogger` interface:

```
```cpp
export class ILogger
{
public:
    virtual ~ILogger() = default; // Virtual destructor.

    // Enumeration for the different log levels.
    enum class LogLevel { Debug, Info, Error };

    // Sets the log level.
    virtual void setLogLevel(LogLevel level) = 0;

    // Logs a single message at the given log level.
    virtual void log(std::string_view message, LogLevel logLevel) = 0;
};
```
```

Next, a concrete `Logger` class is implemented as follows:

```
```cpp
export class Logger : public ILogger
{
public:
    explicit Logger(const std::string& logFilename);
    void setLogLevel(LogLevel level) override;
    void log(std::string_view message, LogLevel logLevel) override;

private:
    // Converts a log level to a human readable string.
    std::string_view getLogLevelString(LogLevel level) const;

    std::ofstream m_outputStream;
    LogLevel m_logLevel { LogLevel::Error };
};
```
```

The implementation of the `Logger` class is straightforward. Once the log file has been opened, each log message is written to it with the log level prepended and then flushed to disk.

```
```cpp
Logger::Logger(const string& logFilename)
{
    m_outputStream.open(logFilename, ios_base::app);
    if (!m_outputStream.good()) {
        throw runtime_error { "Unable to initialize the Logger!" };
    }
    printIn(m_outputStream, "{\
": Logger started.", chrono::system_clock::now()\n");
}
```
```