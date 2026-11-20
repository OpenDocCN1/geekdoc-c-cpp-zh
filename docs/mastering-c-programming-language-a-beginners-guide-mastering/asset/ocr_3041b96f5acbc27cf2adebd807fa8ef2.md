value is returned. A generator function is a type of data stream that may be used to choose values. The data stream is limitless. As a result, we are aimed a lazy evaluation.

Coroutines are functions that can call each other but do not share a stack, allowing them to pause execution at any time to enter a different coroutine. C++20 coroutines are implemented in the true spirit of C++ as a lovely tiny nugget buried behind piles of trash that we have to wade through to get to the enjoyable part. We were dissatisfied with the design because other recent language updates had been done more gracefully, but not coroutines.

Coroutines are further complicated because the C++ standard library does not provide the heap of trash required to access coroutines, so we must create our own and then wade through it.

Future and promise are widely used to explain and even specify C++ coroutines, which is something to be aware of. The types std::future and std::promise in the C++ <future> header have nothing to do with these words. Specifically, for a coroutine promise object, std::promise is not an acceptable type.

# co_await

Now that that's out of the way, C++20 provides us with a new operator called co await. In general, the formula “co_ await a” does the following:

+   - Ensures that the current function, which must be a coroutine, saves all local variables to a heap-allocated object.