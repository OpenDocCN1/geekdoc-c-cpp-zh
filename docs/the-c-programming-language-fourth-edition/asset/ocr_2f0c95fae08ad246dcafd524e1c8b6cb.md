It seems extravagant to recompile a source file each time it is included somewhere, but the text can be a reasonably dense encoding for program interface information, and the compiler need only analyze details actually used (e.g., template bodies are often not completely analyzed until instantiation time; §26.3). Furthermore, most modern C++ implementations provide some form of (implicit or explicit) precompiling of header files to minimize the work needed to handle repeated compilation of the same header.

As a rule of thumb, a header may contain:

+   - ptg10564057
+   - Named namespaces
+   - `namespace N { /* ... */ }`
+   - inline namespaces
+   - `inline namespace N { /* ... */ }`
+   - Type definitions
+   - `struct Point { int x, y; };`
+   - Template declarations
+   - `template<class T> class Z;`
+   - Template definitions
+   - `template<class T> class V { /* ... */ };`
+   - Function declarations
+   - `extern int strlen(const char*);`
+   - inline function definitions