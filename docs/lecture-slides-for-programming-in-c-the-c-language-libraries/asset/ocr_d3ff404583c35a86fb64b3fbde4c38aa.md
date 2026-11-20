# Nested Namespace Definitions

+   name given in namespace declaration can be qualified name in order to succinctly specify nested namespace

+   consider following namespace declaration:

```
```cpp
namespace foo {
    namespace bar {
        namespace impl {
            // ...
        }
    }
}
```
```

+   preceding declaration can be written more succinctly as:

```
```cpp
namespace foo::bar::impl {
    // ...
}
```
```