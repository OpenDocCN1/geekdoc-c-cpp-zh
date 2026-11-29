```
declarations:
// my header :
namespace Mine {
void mf();
// my function
// ...
}
```

ptg10564057

```
void yf();
// your function (not yet put into a namespace)
namespace Mine {
int mg();
// my function
// ...
}
```

When writing new code, I prefer to use many smaller namespaces (see §14.4) rather than putting really major pieces of code into a single namespace. However, that is often impractical when converting major pieces of software to use namespaces.

Another reason to define the members of a namespace in several separate namespace declarations is that sometimes we want to distinguish parts of a namespace used as an interface from parts used to support easy implementation; §14.3 provides an example.