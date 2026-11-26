**error message**
A diagnostic message generated when source code is encountered that prevents an implementation from translating a translation unit. See diagnostic message and warning message.

**error tolerance**
The ability of a system or component to continue normal operation despite the presence of erroneous inputs [IEEE Std 610.12 1990].

**exploit**
Technique that takes advantage of a security vulnerability to violate an explicit or implicit security policy [ISO/IEC TS 17961:2013].

**fail safe**
Pertaining to a system or component that automatically places itself in a safe operating mode in the event of a failure—for example, a traffic light that reverts to blinking red in all directions when normal operation fails [IEEE Std 610.12 1990].

**fail soft**
Pertaining to a system or component that continues to provide partial operational capability in the event of certain failures—for example, a traffic light that continues to alternate between red and green if the yellow light fails [IEEE Std 610.12 1990].

**fatal diagnostic**
A diagnostic message that causes an implementation not to perform the translation.

**fault tolerance**
The ability of a system or component to continue normal operation despite the presence of hardware or software faults [IEEE Std 610.12 1990].

**freestanding environment**
An environment in which C program execution may take place without any benefit of an operating system. Program startup might occur at some function other than `main()`, complex types might not be implemented, and only certain minimal library facilities are guaranteed to be available [ISO/IEC 9899:2011].

**function-like macro**
A `#define` preprocessing directive that defines an identifier immediately followed by zero or more parameters, the ellipsis (...), or a combination of the two, enclosed in parentheses, similar syntactically to a function call. Subsequent instances of the macro name followed by a parenthesized list of arguments in a translation unit are replaced by the replacement list of preprocessing tokens that constitute the remainder of the directive. See object-like macro and unsafe function-like macro [ISO/IEC 9899:2011].