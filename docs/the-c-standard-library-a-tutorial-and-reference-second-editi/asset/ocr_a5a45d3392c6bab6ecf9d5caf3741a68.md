# # A First Complete Example for Using a Mutex and a Lock

Let's look at a first complete example:

```
```cpp
// concurrency/mutex1.cpp

#include <future>
#include <mutex>
#include <iostream>
#include <string>

std::mutex printMutex; // enable synchronized output with print()

void print (const std::string& s)
{
    std::lock_guard<std::mutex> l(printMutex);
    for (char c : s) {
        std::cout.put(c);
    }
    std::cout << std::endl;
}

int main()
{
    auto f1 = std::async (std::launch::async,
                          print, "Hello from a first thread");
    auto f2 = std::async (std::launch::async,
                          print, "Hello from a second thread");
    print("Hello from the main thread");
}
```
```

Here, print() writes all characters of a passed string to the standard output. Thus, without a lock,
the output might be:¹⁹

```
```
HHello from a second thread
ello from a first thread
llo from the main thread

or:

HelloHello fHello from a second ro from am th ft he main irthreadstad
thr
ead
```
```

¹⁹ The fact that each character is written on its own with put() forces the behavior of getting interleaved
characters when multiple parallel writes are performed. When writing each string as a whole, implementations
often will not mix characters, but even this isn't guaranteed.