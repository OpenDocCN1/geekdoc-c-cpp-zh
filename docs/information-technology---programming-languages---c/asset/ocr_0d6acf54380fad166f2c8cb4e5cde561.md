— resource_unavailable_try_again — if policy is launch::async and the system is unable to start a new thread.

8 Remarks: The first signature shall not participate in overload resolution if decay<F>::type is std::launch.

9 [Example:

```
int work1(int value);
int work2(int value);
int work(int value) {
  auto handle = std::async([]{ return work2(value); });
  int tmp = work1(value);
  return tmp + handle.get(); // #1
}
```

[Note: Line #1 might not result in concurrency because the async call uses the default policy, which may use launch::deferred, in which case the lambda might not be invoked until the get() call; in that case, work1 and work2 are called on the same thread and there is no concurrency. — end note] — end example]

# 30.6.9 Class template packaged_task [futures.task]

1 The class template packaged_task defines a type for wrapping a function or callable object so that the return value of the function or callable object is stored in a future when it is invoked.

2 When the packaged_task object is invoked, its stored task is invoked and the result (whether normal or exceptional) stored in the shared state. Any futures that share the shared state will then be able to access the stored result.

```
namespace std {
template<class>
class packaged_task; // undefined

template<class R, class... ArgTypes>
class packaged_task<R(ArgTypes...)> {
public:
  // construction and destruction
  packaged_task() noexcept;
  template<class F>
  explicit packaged_task(F&& f);
  template<class F, class Allocator>
  explicit packaged_task(allocator_arg_t, const Allocator& a, F&& f);
  ~packaged_task();

  // no copy
  packaged_task(packaged_task&) = delete;
  packaged_task& operator=(packaged_task&) = delete;

  // move support
  packaged_task(packaged_task&& rhs) noexcept;
  packaged_task& operator=(packaged_task&& rhs) noexcept;
  void swap(packaged_task& other) noexcept;

  bool valid() const noexcept;

  // result retrieval
  future<R> get_future();
};
```

§ 30.6.9