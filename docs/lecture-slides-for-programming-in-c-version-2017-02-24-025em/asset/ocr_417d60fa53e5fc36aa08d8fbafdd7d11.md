+   - when exception is thrown, control is transferred to nearest handler (in catch clause) with matching type, where “nearest” means handler for try block most recently entered (by thread) and not yet exited
+   - if no matching handler found, `std::terminate()` is called
+   - as control passes from throw expression to handler, destructors are invoked for all automatic objects constructed since try block entered, where automatic objects destroyed in reverse order of construction
+   - process of calling destructors for automatic objects constructed on path from try block to throw expression called **stack unwinding**
+   - object not deemed to be constructed if constructor exits due to exception (in which case destructor will not be invoked)
+   - do not throw exception in destructor since destructors called during exception processing and throwing exception during exception processing will terminate program