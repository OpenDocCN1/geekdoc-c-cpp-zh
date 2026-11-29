is preserved. Before it writes data, any buffer of standard C++ streams flushes the buffer of the corresponding C streams, and vice versa. Of course, this synchronization takes some time. If it isn't necessary, you can turn it off by calling sync_with_stdio(false) before any input or output is done (see Section 15.14.1, page 845).

# 15.2.3 Header Files

The definitions of the stream classes are scattered among several header files:

+   - `<iosfwd>` contains forward declarations for the stream classes. This header file is necessary because it is no longer permissible to use a simple forward declaration, such as class ostream.
+   - `<streambuf>` contains the definitions for the stream buffer class (basic_streambuf<>)
+   - `<istream>` contains the definitions for the classes that support input only (basic_istream<> and basic_iostream<>) and for the classes that support both input and output (basic_iostream<>)
+   - `<ostream>` contains the definitions for the output stream class (basic_ostream<>)
+   - `<iostream>` contains declarations of the global stream objects, such as cin and cout.

Most of the headers exist for the internal organization of the C++ standard library. For the application programmer, it should be sufficient to include <iosfwd> for the declaration of the stream classes and <iostream> or <ostream> when using the input or output functions, respectively. The header <iostream> should be included only if the standard stream objects are to be used. For some implementations, some code is executed at start-up for each translation unit including this header. The code being executed is not that expensive, but it requires loading the corresponding pages of the executable, which might be quite expensive. In general, only those headers defining necessary “stuff” should be included. In particular, header files should include only <iosfwd>, and the corresponding implementation files should then include the header with the complete definition.

For special stream features, such as parametrized manipulators, file streams, or string streams, there are additional headers: <somanip>, <fstream>, <sstream>, and <strstream>. The details about these headers are provided in the sections that introduce these special features.

6 At first, <iostream> might not appear to be a logical choice for declaration of the classes for input and output. However, because there may be some initialization overhead at start-up for every translation unit that includes <iostream> (see the following paragraph for details), the declarations for input and output were put into <iostream>.