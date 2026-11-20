```
int answer_to_the_universe() { auto
coro = fib(6) ;
return std::accumulate(coro |
std::views::drop(4), 0) ;
}
```

# Motivation

Coroutine support in C++ 20 was quite limited. Synchronous generators are standard for coroutines that would be impossible to implement without the technology described in this work. Writing an efficient and appropriately behaved recursive generator; thus, the standard should provide one.

# Design

While the proposed std::generator interface is straightforward, there are a few considerations worth noting.

+   input_view: The std::generator input view is a non-copyable view that models input_range and spawns move-only iterators. The coroutine frame is a one-of-a-kind resource (even if the coroutine handle is copyable). Unfortunately, certain generators can meet the view restrictions but not the view O(1) destruction requirement:

```
template <typename D>
std::generator<D> all (vector<D>
vec) { for(auto & e : vec) {
co_yield e;
}
}
```