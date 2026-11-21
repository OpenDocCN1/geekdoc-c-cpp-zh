![](bbox=[0.28, 0.11, 0.63, 0.24])

# FIGURE 4.1 An example of a race condition produced when top() and pop() stack calls are interrupted.

There is however a noticeable absence in the methods shown above: top() is missing. Instead pop() serves as a combination of top and pop, by removing and returning the top of the stack, throwing an exception in case the stack is empty (lines 41–42). The omission is necessitated by the fact that having separate top and pop methods would introduce a race condition as illustrated in Fig. 4.1.

Apart from this small inconvenience of missing the top method, getting a thread-safe stack seems fairly straightforward. We could even modify/enhance the semantics of pop, to have a thread wait for an item to be pushed on the stack as shown below:

# Listing 4.2: A concurrent stack that allows signaling between “pusher” and “popper” threads.

```
// File : stack_coarse_v2.hpp

template <typename T>
class stack{
private:
    std::condition_variable c;
    ...
};

template <typename T> void stack<T>::push(T & i)
{
    std::lock_guard<std::mutex> lg(l);
    store.push_back(i);
    c.notify_one();
}

template <typename T> T stack<T>::pop()
{
    std::unique_lock<std::mutex> ul(l) ;
    while (store.size() == 0)
        c.wait(ul);
    T temp = std::move(store.at[store.size() - 1]);
    store.pop_back();
    return std::move(temp);
}
```