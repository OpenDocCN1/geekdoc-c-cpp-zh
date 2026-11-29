Note that the order of the thread outputs and the ID values are undefined (see Section 18.2.1, page 967, for details about thread IDs).

Also note that there is a minor difference in the declaration of `get()` between `future` and `shared_future`:

+   • For class `future<>`, `get()` is provided as follows (T is the type of the returned value):
+   ```
+   T future<T>::get(); // general get()
+   T& future<T&>::get(); // specialization for references
+   void future<void>::get(); // specialization for void
+   ```
+   where the first form returns the moved result or a copy of the result.

+   • For class `shared_future<>`, `get()` is provided as follows:
+   ```
+   const T& shared_future<T>::get(); // general get()
+   T& shared_future<T&>::get(); // specialization for references
+   void shared_future<void>::get(); // specialization for void
+   ```
+   where the first form returns a reference to the result value stored in the shared state.

Or, as [N3194:Futures] states:
"The single-use value `get()` is move optimized (e.g., `std::vector<int> v = f.get()` ). ...
The const reference `get()` is access optimized (e.g., `int i = f.get()[3]` )."

This design introduces the risk of lifetime or data race issues if returned values are modified (see Section 18.3.3, page 977, for details).

You could also pass a shared future by reference (that is, declare it as reference and use `std::ref()` to pass it):
```
void doSomething (char c, const shared_future<int>& f)
auto f1 = async(launch::async, doSomething, '1', std::ref(f));
```

Now, instead of using multiple shared future objects all sharing the same shared state, you'd use one shared future object to perform multiple `get()`'s (one in each thread). However, this approach is more risky. As a programmer you have to ensure that the lifetime of `f` (yes, not the shared state it refers to) is not smaller than for the threads started. In addition, note that the member functions of shared futures do not synchronize with themselves, although the shared state `shared_state` is synchronized. So, if you do more than just read data, you might need external synchronization techniques (see Section 18.4, page 982) to avoid data races, which would result in undefined behavior. Or as Lawrence Crowl, one of the authors of the concurrency library, wrote in a private communication: "If the code stays tightly coordinated, passing by reference is fine. If the code may propagate into regions with an incomplete understanding of the purpose and restrictions, passing by value is better. Copying the shared future is expensive, but not so expensive as to justify a latent bug in a large system."

For further details of class `shared_future` see Section 18.3.3, page 976.