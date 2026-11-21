Template metaprogramming, when combined with parameter packs and perfect forwarding, allows us to build highly flexible and reusable APIs. Here, we will build a simple API that processes a list of heterogeneous data and applies different operations based on the type of the arguments. For instance, we may want to process numeric values differently from strings:

```
#include
#include
#include
#include

// Process numeric arguments

template<T>
std::enable_if_t, void>
process(T&& arg) {
    std::cout << "Numeric value: " << arg << std::endl;
}
```