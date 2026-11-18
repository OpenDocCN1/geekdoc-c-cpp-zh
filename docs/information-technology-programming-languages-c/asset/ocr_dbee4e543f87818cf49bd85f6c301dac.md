```
template <class F, class... Args>
 future<invoke_result_t<decay_t<F>, decay_t<Args>...>>
 async(F&& f, Args&&... args);
```

```
template <class F, class... Args>
 future<invoke_result_t<decay_t<F>, decay_t<Args>...>>
 async(launch policy, F&& f, Args&&... args);
```

+   2 Requires: F and each Ti in Args shall satisfy the MoveConstructible requirements, and
+   INVOKE(DECAY_COPY(std::forward<F>(f)),
+   DECAY_COPY(std::forward<Args>(args))...) // see 23.14.3, 33.3.2.2
+   shall be a valid expression

+   3 Effects: The first function behaves the same as a call to the second function with a policy argument of
+   launch::async | launch::deferred and the same arguments for F and Args. The second function
+   creates a shared state that is associated with the returned future object. The further behavior of
+   the second function depends on the policy argument as follows (if more than one of these conditions
+   applies, the implementation may choose any of the corresponding policies):

+   (3.1) — If launch::async is set in policy, calls INVOKE(DECAY_COPY(std::forward<F>(f)), DECAY_
+   COPY(std::forward<Args>(args))...) (23.14.3, 33.3.2.2) as if in a new thread of execution
+   represented by a thread object with the calls DECAY_COPY being evaluated in the thread
+   that called async. Any return value is stored as the result in the shared state. Any excep-
+   tion propagated from the execution of INVOKE(DECAY_COPY(std::forward<F>(f)), DECAY_
+   COPY(std::forward<Args>(args))...) is stored as the exceptional result in the shared state.
+   The thread object is stored in the shared state and affects the behavior of any asynchronous
+   return objects that reference that state.

+   (3.2) — If launch::deferred is set in policy, stores DECAY_COPY(std::forward<F>(f)) and DECAY_
+   COPY(std::forward<Args>(args))... in the shared state. These copies of f and args consti-
+   tute a deferred function. Invocation of the deferred function evaluates INVOKE(std::move(g),
+   std::move(xyz)) where g is the stored value of DECAY_COPY(std::forward<F>(f)) and xyz is
+   the stored copy of DECAY_COPY(std::forward<Args>(args)).... Any return value is stored as
+   the result in the shared state. Any exception propagated from the evaluation of the deferred
+   function is stored as the exceptional result in the shared state. The shared state is not made
+   ready until the function has completed. The first call to a non-timed waiting function (33.6.5)
+   on an asynchronous return object referring to this shared state shall invoke the deferred function
+   in the thread that called the waiting function. Once evaluation of INVOKE(std::move(g),
+   std::move(xyz)) begins, the function is no longer considered deferred. [Note: If this policy is
+   specified together with other policies, such as when using a policy value of launch::async |
+   launch::deferred, implementations should defer invocation or the selection of the policy when
+   no more concurrency can be effectively exploited. — end note]

+   (3.3) — If no value is set in the launch policy, or a value is set that is neither specified in this document
+   nor by the implementation, the behavior is undefined.

+   4 Returns: An object of type future<invoke_result_t<decay_t<F>, decay_t<Args>...>> that refers
+   to the shared state created by this call to async. [Note: If a future obtained from async is moved
+   outside the local scope, other code that uses the future should be aware that the future's destructor
+   may block for the shared state to become ready. — end note]

+   5 Synchronization: Regardless of the provided policy argument,

+   (5.1) — the invocation of async synchronizes with (4.7) the invocation of f. [Note: This statement applies
+   even when the corresponding future object is moved to another thread. — end note] ; and