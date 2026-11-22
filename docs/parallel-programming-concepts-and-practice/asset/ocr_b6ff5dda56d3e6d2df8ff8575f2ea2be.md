```
typedef std::atomic<state_t<5, 5>> atomic_state_t;

std::cout << sizeof(atomic_state_t) << "\t"
<< atomic_state_t().is_lock_free() << std::endl;
}

int main () {
std::cout << "size:lock_free?" << std::endl;

// Let us have a look at the properties of distinct types
statusuint8_t, uint8_t, uint8_t > t>; // 24 bit mutex
statusuint16_t, uint16_t, uint8_t > t>; // 32 bit atomic
statusuint16_t, uint16_t, uint8_t > t>; // 40 bit mutex
statusuint32_t, uint32_t, uint16_t > t>; // 80 bit mutex
statusuint64_t, uint32_t, uint32_t > t>; // 128 bit atomic
}
```

# Listing 5.2: Overview of 128 bit atomic data types.

The output of the program reveals that the 32, 64, and 128 bit structs are atomics with hardware support, i.e. they are lock-free. The 24, 48, and 80 bit structs are not lock-free. In the latter case, the programmer has to decide whether to align the lock-based atomics in an appropriate manner such that they fit into a wider real atomic data type in order to benefit from hardware support. Alternatively, one could choose a more memory efficient implementation that uses expensive locks.

Finally, let us make an important remark: structs and objects that shall be wrapped by `std::atomic<>` are not allowed to have a constructor. By contrast, fundamental data types can be initialized as usual. If you have to perform an explicit initialization of the member variables you can still implement a custom member function that has to be invoked on the to be wrapped object before passing it to `std::atomic`:

```
// instantiate object, initialize it and
// subsequently declare atomic type
T my_object;
my_object.init(arguments); // you have to implement init!
std::atomic<T> my_atomic_object;

// the assignment operator is equivalent
// to: my_atomic_object.store(my_object)
my_atomic_object = my_object;

// access a member variable after loading atomically
std::cout << my_atomic_object.load().member << std::endl;
```

Conceptually, you should treat atomics as a chunk of consecutively stored bytes that can be loaded and stored without interruption. Note that the increment operator acting directly on the atomic is only provided for generic integer types.