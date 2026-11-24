```
#endif

void crossPlatformSleep(int seconds) {
    #ifdef _WIN32
    Sleep(seconds * 1000); // Sleep in milliseconds on Windows
    #else
    sleep(seconds); // Sleep in seconds on Unix-like systems
    #endif
}
```

**Conditional Compilation:** Use preprocessor directives for conditional compilation to include or exclude specific code blocks based on the target platform. This allows you to write platform-specific code segments without cluttering the entire source code.

```
#ifdef _WIN32
#include <windows.h>
#else
#include <unistd.h>
#endif

void platformSpecificFunction() {
    #ifdef _WIN32
    // Windows-specific code
    #else
    // Unix-like system-specific code
    #endif
}
```

**Data Type Sizes:** Be cautious about the size of data types, especially when dealing with file I/O or network communication. Different platforms may have different sizes for fundamental data types, such as int or long. Use standard types like stdint.h for better portability.

```
#include <stdint.h>

int main() {
```