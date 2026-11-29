```
```
#include <opencl_pipe>
using namespace cl;

kernel void reader(pipe<int> p) {
    int val;
    if(p.read(val)) {
        //...
    }
}
```
```

# Example 2

Example of writing to a pipe object.

```
```
#include <opencl_pipe>
using namespace cl;

kernel void writer(pipe<int, pipe_access::write> p) {
    //...
    int val;
    if(p.write(val)) {
        //...
    }
}
```
```

# Example 3

Example of reading from a pipe object using reservations.

```
```
#include <opencl_pipe>
using namespace cl;

kernel void reader(pipe<int, pipe_access::read> p) {
    int val;
    auto rid = p.reserve(1);
    if(rid.read(0, val)) {
        //...
    }
    rid.commit();
}
```
```

# Example 4

Example of using a pipe_storage object and how to create the pipe objects/accessors from it.