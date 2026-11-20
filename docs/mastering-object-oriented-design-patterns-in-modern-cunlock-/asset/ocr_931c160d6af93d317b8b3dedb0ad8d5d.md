```
fly3->operation("Context C");

std::cout << "Total flyweights in use: " << factory.getFlyweightCount() <<
return 0;
}
```

In the example above, the FlyweightFactory::getFlyweight method returns a shared instance if one already exists for a given key, ensuring that multiple objects referencing the same intrinsic state do not duplicate memory. This approach is particularly effective in systems such as graphical applications, where large numbers of similar objects (e.g., trees in a forest, characters in a text editor) can share common attributes like shape, color, or texture.

Advanced C++ designs employ additional techniques to optimize flyweight usage further. Thread safety is one such consideration. When multiple threads concurrently request flyweights, the factory must be designed to prevent data races and ensure consistent behavior. One approach is to use a thread-safe data structure or to wrap access to the flyweight container using locks. C++17's std::shared_mutex can be employed to allow multiple concurrent readers along with exclusive write access when necessary:

```
#include <shared_mutex>

class ThreadSafeFlyweightFactory {
private:
std::unordered_map<std::string, std::shared_ptr<Flyweight>> flyweights;
mutable std::shared_mutex mutex; // Allows multiple readers, single writer
public:
std::shared_ptr<Flyweight> getFlyweight(const std::string& key) {
{
std::shared_lock<std::shared_mutex> readLock(mutex);
auto it = flyweights.find(key);
if (it != flyweights.end()) {
return it->second;
}
}

// Upgrade to unique lock for writing
std::unique_lock<std::shared_mutex> writeLock(mutex);
// Double-check to handle race conditions
auto it = flyweights.find(key);
if (it != flyweights.end()) {
return it->second;
}
}
```