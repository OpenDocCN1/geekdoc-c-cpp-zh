# void allocator::deallocate (pointer p, size_type num)

+   - Frees the storage to which p refers.
+   - The storage of p has to be allocated by allocate() of the same or an equal allocator.
+   - The elements must have been destroyed already.

# void allocator::construct (U* p, Args&&... args)

+   - Initializes the storage of one element to which p refers with args.
+   - Default: ::new((void*)p) U(std::forward<Args>(args)...).
+   - Before C++11, the second argument was a const T&.

# void allocator::destroy (U* p)

+   - Destroys the object to which p refers without deallocating the storage.
+   - Calls the destructor for the object.
+   - Default: p->~U().

# bool operator== (const allocator& a1, const allocator& a2)

+   - Returns true if allocators a1 and a2 are interchangeable.
+   - Two allocators are interchangeable if storage allocated from each can be deallocated via the other.
+   - Before C++11, to be usable by the standard containers, allocators of the same type were required to be interchangeable, so that this function always had to return true.

# bool operator!= (const allocator& a1, const allocator& a2)

+   - Returns true if two allocators are not interchangeable.
+   - It is equivalent to !(a1 == a2).
+   - Before C++11, to be usable by the standard containers, allocators of the same type were required to be interchangeable, so that this function always had to return false.

# allocator select_on_container_copy_construction ()

+   - Returns the allocator to be used to copy the allocator on container copy construction.
+   - Default: returns *this.
+   - Provided since C++11.