+   - An xvalue (expiring value) is an expression that:
+     - refers to an object (usually near the end of its lifetime);
+     - has an identity; and
+     - is deemed to be safe to use as the source for a move.

+   - An xvalue is a kind of rvalue.

+   - An xvalue is the result of certain kinds of expressions involving rvalue references.

+   - The result of calling a function whose return type is an rvalue reference type is an xvalue. Example:

```
```
std::string s("Hello");
std::string t = std::move(s); // std::move(s) is xvalue
```
```

+   - In the above example, the template function std::move converts its argument to an xvalue (since it returns an rvalue reference type).

+   - Unnamed rvalue references to objects are xvalues.

```
```
std::string s("Hello");
std::string t;
t = static_cast<std::string&&>(s);
// static_cast<std::string&&>(s) is xvalue
```
```