+   std::future provides access to promise-future shared state for reading result

+   declaration:

```
template <class T> class future;
```

+   T is type of result associated with future (which can be void)

+   movable but not copyable

+   get member function retrieves result, blocking if result not yet available

+   get may be called only once

+   wait member function waits for result to become available without actually retrieving result