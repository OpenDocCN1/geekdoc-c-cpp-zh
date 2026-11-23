```
NewLoggerAdapter() {
    std::cout << "NewLoggerAdapter constructor" << std::endl;
}
virtual void log(const std::string& str) {
    Logger::log(Logger::kLogLevelInfo, str);
}
};
```

Code snippet from LoggerAdapter/LoggerAdapter.h

# Using an Adapter

Since adapters exist to provide a more appropriate interface for the underlying functionality, their use should be straightforward and specific to the particular case. Given the previous example, the following program uses the new simplified interface for the `Logger` class:

![](bbox=[0.06, 0.38, 0.12, 0.45])

```
#include "LoggerAdapter.h"

int main() {
    NewLoggerAdapter logger;
    logger.log("Testing the logger.");
    return 0;
}
```

Code snippet from LoggerAdapter/TestLoggerAdapter.cpp

When you compile and run this example, it will produce the following output:

```
Logger constructor
NewLoggerAdapter constructor
INFO: Testing the logger.
```

# THE DECORATOR PATTERN

The decorator pattern is exactly what it sounds like — a “decoration” on an object. The pattern is used to change the behavior of an object at run time. Decorators are a lot like subclasses, but their effects can be temporary. For example, if you have a stream of data that you are parsing and you reach data that represents an image, you could temporarily decorate the stream object with an ImageStream object. The ImageStream constructor would take the stream object as a parameter and would have built-in knowledge of image parsing. Once the image is parsed, you could continue using the original object to parse the remainder of the stream. The ImageStream acts as a decorator because it adds new functionality (image parsing) to an existing object (a stream).

# Example: Defining Styles in Web Pages

As you may already know, web pages are written in a simple text-based structure called HyperText Markup Language (HTML). In HTML, you can apply styles to a text by using style tags, such as