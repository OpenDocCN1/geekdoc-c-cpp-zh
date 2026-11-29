# ## 18.9 Review Answers

+   1. An input stream
+   2. An output stream
+   3. You need to `#include <fstream>`
+   4. `ifstream` is used to read data from a file. `ofstream` is used to write data to a file.
+   5. `ifstream input;`
+      `ofstream output;`
+   6. `input.open("TextFile.txt");`
+   7. `output.close();`
+   8. The `eof()` function is a member function. It returns `true` if the program has reached the end of the file.
+   9. File input and output are useful because files provide a way to store data permanently. With keyboard input and screen output, the data is temporary and disappears once the program is finished. The data stored in files on the other hand remains the same until another program changes it. Also, an input file can be used by many programs at the same time without having to store multiple copies or re-enter the data over and over again.
+   10. The first `cin` statement the next non-whitespace character into c, but the call to `cin.get()` stores the next character in c whether it is whitespace or not.

# ## 18.10 Further Reading

+   - http://www.cprogramming.com/tutorial/lesson10.html
+   - http://www.cplusplus.com/doc/tutorial/files/
+   - http://www.tutorialspoint.com/cplusplus/cpp_files_streams.htm