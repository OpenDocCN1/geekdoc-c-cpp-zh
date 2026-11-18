+   - (21.1) — `promise_already_satisfied` if the stored task has already been invoked.
+   - (21.2) — `no_state` if *this has no shared state.

```
void reset();
```

22 Effects: As if *this == packaged_task(std::move(f)), where f is the task stored in *this. [Note: This constructs a new shared state for *this. The old state is abandoned (33.6.5). — end note]

+   - 23 Throws:

+   - (23.1) — `bad_alloc` if memory for the new shared state could not be allocated.
+   - (23.2) — any exception thrown by the move constructor of the task stored in the shared state.
+   - (23.3) — `future_error` with an error condition of `no_state` if *this has no shared state.

# ## 33.6.10.2 packaged_task globals [futures.task.nonmembers]

```
template <class R, class... ArgTypes>
void swap(packaged_task<R(ArgTypes...)>& x, packaged_task<R(ArgTypes...)>& y) noexcept;
```

+   - 1 Effects: As if by x.swap(y).

```
template <class R, class Alloc>
struct uses_allocator<packaged_task<R>, Alloc>
: true_type {};
```

+   - 2 Requires: Alloc shall be an Allocator (20.5.3.5).