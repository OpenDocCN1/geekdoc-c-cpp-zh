+   What is wrong with the following code?

```
void func(const std::string&);
std::string s("one");
const char* p = "two";
func(std::string(s) + std::string(", ") + std::string(p));
func(std::string(p) + std::string(", ") + std::string(s));
```

+   Unnecessary temporaries!

+   Fix:

```
func(s + ", " + p);
func(p + ", "s + s);
```