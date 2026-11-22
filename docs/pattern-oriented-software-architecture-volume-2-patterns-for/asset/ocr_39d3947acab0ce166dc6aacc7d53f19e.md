```
thr_create
    (stack_size, stack_pointer,
     entry_point_function, arg, flags, t_id);
}
.
} // ... Other methods omitted.
```

The Thread_Manager class also provides methods for joining and canceling threads that can be ported to other operating systems.

+   3 Consider allowing applications controlled access to implementation details. One benefit of defining a wrapper facade is to make it hard to write incorrect or non-portable applications. For example, wrapper facades can shield applications from error-prone or platform-specific implementation details, such as whether a socket is represented as a pointer or an integer. Cases may arise, however, where the extra abstraction and type safety actually prevent programmers from using a wrapper facade in useful ways not anticipated by its designer. This experience can be frustrating and may discourage programmers from leveraging other benefits of wrapper facades.

A common solution to the problem of "too much" abstraction is to provide an "escape hatch" mechanism or open implementation technique, such as AOP [KLM+97]. This design allows applications to access implementation details in a controlled manner.

+   The SOCK_Stream class defines a pair of methods that set and get the underlying SOCKET handle:

```
class SOCK_STREAM {
public:
    // Set/get the underlying SOCKET handle.
    void set_handle (SOCKET h) { handle_ = h; }
    SOCKET get_handle () const { return handle_; }
}
```

These methods can be used to set and get certain Socket options, such as support for "out-of-band" data [Ste98], that were not defined by the original Socket wrapper facades.

Escape-hatch mechanisms should be used sparingly of course, because they decrease portability and increase the potential for errors, thereby nullifying key benefits of the Wrapper Facade pattern. If applications use certain escape hatches repeatedly in similar situations, it may indicate that explicit methods should be added to the public interface of the wrapper facade. The Extension Interface