+   • The POSIX Pthreads, Solaris, and Win32 thread-specific storage APIs store pointers to thread-specific objects as void* s. Although this approach provides maximal flexibility, it is error-prone because void* s eliminate type-safety.

To overcome these limitations the Thread-Specific Storage pattern defines a thread-specific object proxy. Each proxy applies the Proxy pattern [GoF95] [POSA1] to define an object that acts as a ‘surrogate’ for a thread-specific object. Application threads that invoke methods on a proxy appear to access an ordinary object, when in fact the proxy forwards the methods to a thread-specific object. This design shields applications from knowing when or how thread-specific storage is being used. It also allows applications to use higher-level, type-safe, and platform-independent wrapper facades [47] to access thread-specific objects managed by lower-level C function APIs.

The implementation of thread-specific object proxies can be divided into three sub-activities:

# 2.1 Define the thread-specific object proxy interfaces. For the thread-specific object there are two strategies for designing a proxy interface, polymorphism or parameterized types:

+   • Polymorphism. In this strategy an abstract proxy class declares and implements the data structures and methods that every proxy supports. Examples include the key that the thread-specific object set associates with a particular ‘logically global’ object, or the lock needed to avoid race conditions when creating this key.

Access to the concrete methods offered by thread-specific objects is provided by subclasses of the general Proxy, with one class for each type of thread-specific object. Before forwarding client application requests to the corresponding methods in the thread-specific object, a proxy first retrieves an object pointer from the thread-specific object set via the key stored in the proxy.

Using polymorphism to implement a proxy is a common strategy [POSA1]. It can incur overhead, however, due to the extra level of indirection caused by dynamic binding.

+   • Parameterized types. In this strategy the proxy can be parameterized by the types of objects that will reside in thread-specific storage. As with the polymorphism strategy described above, the proxy mechanism only declares and implements the