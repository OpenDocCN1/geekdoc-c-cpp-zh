```
#include <cstddef>
#include <limits>
#include <memory>
class TwoBufs {
public:
    TwoBufs(std::::size_t aSize, std::::size_t bSize) :
        a_(std::::make_unique<char[]>(aSize)),
        b_(std::::make_unique<char[]>(bSize)) {}
    ~TwoBufs() {}
    // ...
private:
    std::::unique_ptr<char[]> a_;
    std::::unique_ptr<char[]> b_;
};

void doWork() {
    // This will not leak memory.
    TwoBufs x(1000000,
              std::::numeric_limits<std::::size_t>::max());
}
```