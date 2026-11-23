
uses __func__, a predefined variable defined by the C++ standard that contains the name of the current function.

```cpp
#define LOG(...) Logger::log(__func__, "()", "", __VA_ARGS__)
```

This macro replaces every call to LOG() in your code with a call to Logger::log(). The macro automatically includes the function name as first argument to Logger::log(). For example, suppose you call the macro as follows:

```cpp
LOG("The value is: ", value);
```

The LOG() macro replaces this with the following:

```cpp
Logger::log(__func__, "()", "", "The value is: ", value);
```

Start-time debug mode needs to parse the command-line arguments to find out whether it should enable debug mode. Unfortunately, there is no standard functionality in C++ for parsing command-line arguments. This program uses a simple isDebugSet() function to check for the debug flag among all the command-line arguments, but a function to parse all command-line arguments would need to be more sophisticated.

```cpp
bool isDebugSet(int argc, char** argv) {
    auto parameters = {views::counted(argv, argc)};
    return ranges::contains(parameters, string_view { "-d" });
}
```

Some arbitrary test code is used to exercise the debug mode in this example. Two classes are defined, ComplicatedClass and UserCommand. Both classes define an operator<< to write instances of them to a stream. The Logger class uses this operator to dump objects to the log file.

```cpp
class ComplicatedClass { /* ... */ };
ostream& operator<<(ostream& outStream, const ComplicatedClass& src)
{
    outStream << "ComplicatedClass";
    return outStream;
}
```

```cpp
class UserCommand { /* ... */ };
ostream& operator<<(ostream& outStream, const UserCommand& src)
{
    outStream << "UserCommand";
    return outStream;
}
```

Here is some test code with a number of log calls:

```cpp
UserCommand getNextCommand(ComplicatedClass* obj)
{
    UserCommand cmd;
    return cmd;
}
```

```cpp
void processUserCommand(const UserCommand& cmd)
{
  // Details omitted for brevity.
}
```

```cpp
void trickyFunction(ComplicatedClass* obj)
{
  LOG("given argument: ", *obj);
  for (size_t i { 0 }; i < 100; ++i) {
    UserCommand cmd { getNextCommand(obj) };
    LOG("retrieved cmd # ", i, ": ", cmd);
  }
  try {
    processUserCommand(cmd);
  } catch (const exception& e) {
    LOG("exception from processUserCommand: ", e.what());
  }
}
```

```cpp
int main(int argc, char** argv)
{
  Logger::enableLogging(isDebugSet(argc, argv));
  if (Logger::isLoggingEnabled()) {
    // Print the command-line arguments to the trace.
    for (size_t i { 0 }; i < argc; ++i) {
      LOG("Argument: ", argv[i]);
    }
  }
  ComplicatedClass obj;
  trickyFunction(&obj);
  // Rest of the function not shown.
}
```

There are two ways to run this application:

- STDebug
- STDebug -d

Debug mode is activated only when the -d argument is specified on the command line.

> WARNING: Macros in C++ should be avoided as much as possible because they can be hard to debug. However, for logging purposes, using a simple macro can be acceptable, and it makes using the logging code much easier. Even so, with std::source_location, discussed in Chapter 14, the example can be modified to avoid the use of a macro. This is the topic of one of the exercises at the end of this chapter.

## Compile-Time Debug Mode

Instead of enabling or disabling debug mode through a command-line argument, you could also use a preprocessor symbol such as `DEBUG_MODE` and `#ifdef`s to selectively compile the debug code into your program. To generate a debug version of this program, you would have to compile it with the symbol `DEBUG_MODE` defined. Your compiler allows you to define symbols during compilation; consult your compiler documentation for details. For example, GCC allows you to specify `-Ddebug` through the command line. Microsoft Visual C++ allows you to specify the symbols through the Visual Studio IDE or by specifying `/D symbol` if you use the Visual C++ command-line tools. Instead of using a custom `DEBUG_MODE` symbol, you could also use the `NDEBUG` symbol, which is defined by a compiler for release builds and not for debug builds.

The advantage of this technique is that your debug code is not compiled into the "release" binary and so does not increase its size. The disadvantage is that there is no way to enable debugging at a customer site for testing or following the discovery of a bug.

An example implementation is given in CTDebug.cpp in the downloadable source code archive. One important remark on this implementation is that it contains the following definition for the `LOG()` macro:

```cpp
#ifdef DEBUG_MODE
#define LOG(...) Logger::log(__func__, "() : ", __VA_ARGS__)
#else
#define LOG(...) (void)0
#endif
```

That is, if `DEBUG_MODE` is not defined, then all calls to `LOG()` are replaced with nothing, called _no-ops_.

> WARNING. Be careful not to put any code that must be executed for correct program functioning inside your `LOG()` calls. For example, the following line of code could be asking for trouble:
> LOG("Result: ", calculateResult());
> If `DEBUG_MODE` is not defined, the preprocessor replaces all `LOG()` calls with no-ops, which means that the call to `calculateResult()` is removed as well!

As logging code is removed if `DEBUG_MODE` is not defined, it could mean that certain variables might be unused, which can trigger compiler warnings. Using the `[[maybe_unused]]` attribute (see Chapter 1, "A Crash Course in C++ and the Standard Library") avoids such warnings. For example:

```cpp
int main([[maybe_unused]] int argc, [[maybe_unused]] char** argv)
{
    #ifdef DEBUG_MODE
    // Print the command-line arguments to the trace.
    for (size_t i { 0 }; i < argc; ++i) { LOG("Argument: ", argv[i]); }
    #endif

    ComplicatedClass obj;
    trickyFunction(obj);
} // Rest of the function not shown.
```

## Run-Time Debug Mode

The most flexible way to provide a debug mode is to allow it to be enabled or disabled at run time. One way to provide this feature is to supply an asynchronous interface that controls debug mode on the fly. This interface could be an asynchronous command that makes an interprocess call into the application (for example, using sockets, signals, or remote procedure calls). This interface could also take the form of a menu command in the user interface. C++ provides no standard way to perform interprocess communication or to implement user interfaces, so an example of this technique is not shown.

## Ring Buffers

Debug mode is useful for debugging reproducible problems and for running tests. However, bugs often appear when the program is running in non-debug mode, and by the time you or the customer enables debug mode, it is too late to gain any information about the bug. One solution to this problem is to enable tracing in your program at all times. You usually need only the most recent traces to debug a program, so you should store only the most recent traces at any point in a program's execution. One way to provide for this is through careful use of log file rotations.

However, for performance reasons, it's better that you don't log these traces continuously to disk. Instead, store them in memory and provide a mechanism to dump all the trace messages to standard error or to a log file if the need arises.

A common technique is to use a ring buffer, or circular buffer, to store a fixed number of messages, or messages in a fixed amount of memory. When the buffer fills up, it starts writing messages at the beginning of the buffer again, overwriting the older messages. This cycle can repeat indefinitely. The following sections provide an implementation of a ring buffer and show you how you can use it in your programs.

## Ring Buffer Interface

The following RingBuffer class provides a simple ring buffer storing messages. The client specifies the number of entries in the constructor and adds messages with the addEntry() member function. Once the number of entries exceeds the number allowed, new entries overwrite the oldest entries in the buffer. The class also provides the option to output entries to a stream as they are added to the buffer. The client can specify an output stream in the constructor and can reset it with the setOutput() member function. Finally, the operator<< streams the entire buffer to an output stream. This implementation uses a variadic template member function, discussed in Chapter 26.

```cpp
export class RingBuffer final
{
    public:
    // Constructs a ring buffer with space for numEntries.
    // Entries are written to *outStream as they are queued (optional).
    explicit RingBuffer(std::size_t numEntries = DefaultNumEntries,
                        std::ostream* outStream = nullptr);
}
```
