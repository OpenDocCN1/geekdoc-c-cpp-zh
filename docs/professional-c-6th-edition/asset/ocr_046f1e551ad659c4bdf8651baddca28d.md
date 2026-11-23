# # Compile-Time Debug Mode

Instead of enabling or disabling debug mode through a command-line argument, you could also use a preprocessor symbol such as `DEBUG_MODE` and `#ifdef`s to selectively compile the debug code into your program. To generate a debug version of this program, you would have to compile it with the symbol `DEBUG_MODE` defined. Your compiler allows you to define symbols during compilation; consult your compiler documentation for details. For example, GCC allows you to specify `-Ddebug` through the command line. Microsoft Visual C++ allows you to specify the symbols through the Visual Studio IDE or by specifying `/D symbol` if you use the Visual C++ command-line tools. Instead of using a custom `DEBUG_MODE` symbol, you could also use the `NDEBUG` symbol, which is defined by a compiler for release builds and not for debug builds.

The advantage of this technique is that your debug code is not compiled into the "release" binary and so does not increase its size. The disadvantage is that there is no way to enable debugging at a customer site for testing or following the discovery of a bug.

An example implementation is given in CTDebug.cpp in the downloadable source code archive. One important remark on this implementation is that it contains the following definition for the `LOG()` macro:

```
#ifdef DEBUG_MODE
#define LOG(...) Logger::log(__func__, "() : ", __VA_ARGS__)
#else
#define LOG(...) (void)0
#endif
```

That is, if `DEBUG_MODE` is not defined, then all calls to `LOG()` are replaced with nothing, called _no-ops_.

> > WARNING. Be careful not to put any code that must be executed for correct program functioning inside your `LOG()` calls. For example, the following line of code could be asking for trouble:
> > LOG("Result: ", calculateResult());
> > If `DEBUG_MODE` is not defined, the preprocessor replaces all `LOG()` calls with no-ops, which means that the call to `calculateResult()` is removed as well!

As logging code is removed if `DEBUG_MODE` is not defined, it could mean that certain variables might be unused, which can trigger compiler warnings. Using the `[[maybe_unused]]` attribute (see Chapter 1, "A Crash Course in C++ and the Standard Library") avoids such warnings. For example:

```
int main([[maybe_unused]] int argc, [[maybe_unused]] char** argv)
{
    #ifdef DEBUG_MODE
    // Print the command-line arguments to the trace.
    for (size_t i { 0 }; i < argc; ++i) { LOG("Argument: ", argv[i]); }
    #endif

    ComplicatedClass obj;
}
```