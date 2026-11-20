# Example:

```
#include <iostream>
#include <memory>
void foo(std::shared_ptr<int> j)
{
(*j)++;
}
int main() {
// auto pointer = new int(20); //
// illegal, no direct assignment
// Constructed a std::shared_ptr
auto pointer = std::make_
shared<int>(20); foo(pointer);
std::cout << *pointer << std::endl;
// before leaving the scope the
shared_ptr will be destructed
return 0;
}
```

The get() function of std::shared ptr may be used to obtain the raw pointer, and the reset() method can be used to lower the reference count (). Use use count to see an object's reference count ().

# Example:

```
auto pointer =
std::make_shared<int>(20);
auto pointer3 = pointer;
auto pointer4 = pointer;
int *g = pointer.get(); // no
increase of reference count
```