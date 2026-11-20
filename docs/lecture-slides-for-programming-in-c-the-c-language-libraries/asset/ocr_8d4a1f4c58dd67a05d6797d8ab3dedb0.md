+   - std::thread class provides means to create new thread of execution, wait for thread to complete, and perform other operations to manage and query state of thread
+   - thread object may or may not be associated with thread (of execution)
+   - thread object that is associated with thread said to be joinable
+   - default constructor creates thread object that is unjoinable
+   - can also construct thread object by providing callable entity (e.g., function or functor) and arguments (if any), resulting in new thread invoking callable entity
+   - thread function provided with copies of arguments so must use reference wrapper class like std::reference_wrapper for reference semantics
+   - thread class is movable but not copyable
+   - each thread object has ID
+   - IDs of joinable thread objects are unique
+   - all unjoinable thread objects have same ID, distinct from ID of every joinable thread object