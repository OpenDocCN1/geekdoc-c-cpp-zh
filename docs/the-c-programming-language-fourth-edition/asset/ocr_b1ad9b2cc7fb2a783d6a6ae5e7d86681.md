```
f(); // error : we can't call an int
::f(); // OK: call the global function
}
```

Classes are namespaces (§16.2).

# 14.2.2 using-Declarations

When a name is frequently used outside its namespace, it can be a bother to repeatedly qualify it with its namespace name. Consider:

```
#include<string>
#include<vector>
#include<sstream>
std::vector<std::string> split(const std::string& s)
// split s into its whitespace-separated substrings
{
std::vector<std::string> res;
ptg10564057
std::istringstream iss(s);
for (std::string buf; iss>>buf;)
res.push_back(buf);
return res;
}
```