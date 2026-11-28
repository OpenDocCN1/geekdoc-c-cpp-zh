# **7.8.6 Example with Maps, Strings, and Sorting Criterion at Runtime**

The example here is for advanced programmers rather than STL beginners. You can take it as an example of both the power and the problems of the STL. In particular, this example demonstrates the following techniques:

+   * How to use maps, including the associative array interface
+   * How to write and use function objects
+   * How to define a sorting criterion at runtime
+   * How to compare strings in a case-insensitive way

```
// cont/mapcmp1.cpp
#include <iostream>
#include <iomanip>
#include <map>
#include <string>
#include <algorithm>
#include <cctype>
using namespace std;
//function object to compare strings
// allows you to set the comparison criterion at runtime
// allows you to compare case insensitive
class Runtime5tringCmp {
public:
// constants for the comparison criterion
enum cmp_mode {normal, nocase};
private:
// actual comparison mode
const cmp_mode mode;
// auxiliary function to compare case insensitive
static bool nocase_compare(char c1, char c2) {
return toupper(c1) < toupper(c2);
}
public:
// constructor: initializes the comparison criterion
RuntimeStringCmp(cmp_mode m=normal) : mode(m) {}
// the comparison
bool operator()(const string& s1, const string& s2) const {
```