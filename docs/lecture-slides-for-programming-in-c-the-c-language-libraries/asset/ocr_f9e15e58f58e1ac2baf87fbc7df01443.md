```
```cpp
#include <cstdint>
// heap-allocated array of bounded size
template <class T>
class bvec {
public:
    // create empty vector that can hold max_size elements
    // why is this implementation extremely inefficient?
    bvec(std::size_t max_size) {
        start_ = new T[max_size];
        end_ = start_ + max_size;
        finish_ = start_; // mark array empty
    }
    // why is this implementation extremely inefficient?
    ~bvec() {
        delete[] start_;
    }
    // ...
private:
    T* start_; // start of storage for element data
    T* finish_; // one past end of element data
    T* end_; // end of storage for element data
};
```
```