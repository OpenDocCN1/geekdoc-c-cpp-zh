```
std::shared_ptr<std::ofstream> fp(new std::ofstream("tmpfile.txt"),
                                  FileDeleter("tmpfile.txt"));
... 
}
```

Here, we initialize a shared_ptr with a newly created output file (see Section 15.9, page 791). The passed FileDeleter ensures that this file gets closed and deleted with the standard C function remove(), provided in <cstdio> when the last copy of this shared pointer loses the ownership of this output stream. Because remove() needs the filename, we pass this as an argument to the constructor of FileDeleter.

Our second example demonstrates how to use shared_ptrs to deal with shared memory.8

```
// util/sharedptr3.cpp

#include <memory> //for shared_ptr
#include <sys/mman.h> //for shared memory
#include <fcntl.h>
#include <unistd.h>
#include <cstring> //for strerror()
#include <cerrno> //for errno
#include <string>
#include <iostream>

class SharedMemoryDetacher
{
public:
    void operator () (int* p) {
        std::cout << "unlink /tmp1234" << std::endl;
        if (shm_unlink("/tmp1234") != 0) {
            std::cerr << "0OPS: shm_unlink() failed" << std::endl;
        }
    };
};

std::shared_ptr<int> getSharedIntMemory (int num)
{
    void* mem;
    int shmfd = shm_open("/tmp1234", O_CREAT|O_RDWR, S_IRWXU|S_IRWXG);
    if (shmfd < 0) {
        throw std::string(strerror(errno));
    }
}
```

8 There are multiple system-dependent ways to deal with shared memory. Here, the standard POSIX way with shm_open() and mmap() is used, which requires shm_unlink() to be called to release the (persistent) shared memory.