Reference-counted smart pointers solve a lot of memory management issues, such as double deletion. For example, suppose you have the following two raw pointers pointing to the same memory. The Simple class is introduced earlier in this chapter and simply prints out messages when an instance is created and destroyed.

```
Simple* mySimple1 { new Simple{} };
```

```
Simple* mySimple2 { mySimple1 }; // Make a copy of the pointer.
```

Deleting both raw pointers will result in a double deletion:

```
delete mySimple2;
```

```
delete mySimple1;
```

Of course, you'll (ideally) never find code like this, but it can happen when there are several layers of function calls involved, where one function deletes the memory, while another function has already done so.

By using the shared_ptr reference-counted smart pointer, such double deletions are avoided:

```
auto smartPtr1 { make_shared<Simple>() };
```

```
auto smartPtr2 { smartPtr1 }; // Make a copy of the pointer.
```

In this case, when both smart pointers go out of scope or are reset, only then is the Simple instance freed, exactly once.

All these works correctly only when there are no raw pointers involved! For example, suppose you allocate some memory using new and then create two shared_ptr instances referring to the same raw pointer:

```
Simple* mySimple { new Simple{} };
```

```
shared_ptr<Simple> smartPtr1 { mySimple };
```

```
shared_ptr<Simple> smartPtr2 { mySimple };
```

Both these smart pointers will attempt to delete the same object when they are destroyed. Depending on your compiler, this piece of code might crash! If you do get output, it could be as follows:

```
Simple constructor called!
```

```
Simple destructor called!
```

```
Simple destructor called!
```

Yikes! One call to the constructor and two calls to the destructor? You get the same problem with unique_ptr. You might be surprised that even the reference-counted shared_ptr class behaves this way. However, this is correct behavior. The only safe way to have multiple shared_ptr instances point to the same memory is to simply copy such shared_ptrs.

# Casting a shared_ptr

Just as a raw pointer of a certain type can be cast to a pointer of a different type, a shared_ptr storing a certain type can be cast to a shared_ptr of another type. Of course, there are restrictions of what type can be cast to what type. Not all casts are valid. The functions that are available to cast shared_ptrs are const_pointer_cast(), dynamic_pointer_cast(), static_pointer_cast(), and reinterpret_pointer_cast(). These behave and work similar to the non-smart pointer casting functions const_cast(), dynamic_cast(), static_cast(), and reinterpret_cast(), which are discussed in detail with examples in Chapter 10.

Note that these casts work only with shared_ptr and not with unique_ptr.