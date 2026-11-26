str2 can now be used to contain (and therefore also manipulate) character buffers containing null characters, too, for instance.

# Caution

Do not confuse the literal operator "s" working with std::string with that in std::chrono, as seen here:

```
std::chrono::seconds timeInSec(100s); // 100 seconds
std::string timeInText = "100"s; // string "100"
```

The former indicates time in seconds and is an integer literal, while the latter gives a string.

# Using std::string_view (Amended in C++20)

The std::string class can be used to create copies, like this:

```
string strOriginal("Hello string");
string strCopy(strOriginal);
string strCopy2(strCopy);
string strCopy3;
strCopy3 = strCopy2;
```

However, if you intend to use copies of strOriginal to just perform read operations, then the copy step in itself is an avoidably expensive operation. The string_view utility class allows you to view the original string without creating a copy of it:

```
string strOriginal("Hello string view");
string_view strCopy(strOriginal);
string_view strCopy2(strCopy);
string_view strCopy3(strCopy2);
cout << strCopy3; // Hello string view
```

string_view provides a plethora of useful methods, as Listing 16.9 shows.

# Input

# Listing 16.9 Using std::string_view for Basic String Operations

```
#include<string_view>
#include<iostream>
using namespace std;
int main()
{
```