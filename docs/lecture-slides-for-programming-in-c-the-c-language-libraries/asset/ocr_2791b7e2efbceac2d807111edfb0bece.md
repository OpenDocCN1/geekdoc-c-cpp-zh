```
#include <iostream>

// unspecialized version
template <class T>
typename std::ostream& printPointee(
    typename std::ostream& out, const T* p)
    {return out << *p << '\n';}

// specialization
template <>
typename std::ostream& printPointee<void>(
    typename std::ostream& out, const void* p)
    {return out << *static_cast<const char*>(p) << '\n';}

int main() {
    int i = 42;
    const int* ip = &i;
    char c = 'A';
    const void* vp = &c;
    printPointee(std::cout, ip);
    printPointee(std::cout, vp);
}

/* Output:
42
A
*/
```