```
public:

using value_type = T;

// Constructor to initialize the memory pool

PoolAllocator(size_t poolSize = 1024) : poolSize(poolSize) {

allocatePool();

}

// Destructor to free the memory pool

~PoolAllocator() {

for (auto block : memoryPool) {

::operator delete(block);

}

}

// Allocate memory for n objects

T* allocate(size_t n) {
```