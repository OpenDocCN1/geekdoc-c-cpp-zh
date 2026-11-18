For example, concurrent accesses through references returned by shared_future::get() (33.6.8) must either use read-only operations or provide additional synchronization. — end note]

# 33.6.6 Class template promise [futures.promise]

```
namespace std {
template <class R>
class promise {
public:
  promise();
  template <class Allocator>
  promise(allocator_arg_t, const Allocator& a);
  promise(promise& rhs) noexcept;
  promise(const promise& rhs) = delete;
  ~promise();

  // assignment
  promise& operator=(promise& rhs) noexcept;
  promise& operator=(const promise rhs) = delete;
  void swap(promise& other) noexcept;

  // retrieving the result
  future<R> get_future();

  // setting the result
  void set_value(see below );
  void set_exception(exception_ptr p);

  // setting the result with deferred notification
  void set_value_at_thread_exit(see below );
  void set_exception_at_thread_exit(exception_ptr p);
};

template <class R>
void swap(promise<R>& x, promise<R>& y) noexcept;

template <class R, class Alloc>
struct uses_allocator<promise<R>, Alloc>;
}
```

1 The implementation shall provide the template promise and two specializations, promise<R&> and promise<void>. These differ only in the argument type of the member functions set_value and set_value_at_thread_exit, as set out in their descriptions below.

2 The set_value, set_exception, set_value_at_thread_exit, and set_exception_at_thread_exit member functions behave as though they acquire a single mutex associated with the promise object while updating the promise object.

3 Requires: Alloc shall be an Allocator (20.5.3.5).

```
promise();
template<class Allocator>
promise(allocator_arg_t, const Allocator& a);
```