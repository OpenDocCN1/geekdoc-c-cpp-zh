# Smart Pointers

+   smart pointer is object that has interface similar to raw pointer (e.g., provides operations such as indirection/dereferencing and assignment) but offers some additional functionality

+   smart pointers provide RAII mechanism for managing memory resource (i.e., pointed-to memory)

+   unlike raw pointer, smart pointer owns its pointed-to memory

+   consequently, smart pointer must provide mechanism for deallocating pointed-to memory when no longer needed

+   some smart-pointer types allow only exclusive ownership, while others allow shared ownership

+   destructor for smart pointer releases memory to which pointer refers if no longer needed (i.e., no other owners remain)

+   smart pointers play crucial role in writing exception-safe code

+   smart pointers should always be used (instead of raw pointers) when ownership of piece of memory needs to be tracked (e.g., so that it can be deallocated when no longer needed)