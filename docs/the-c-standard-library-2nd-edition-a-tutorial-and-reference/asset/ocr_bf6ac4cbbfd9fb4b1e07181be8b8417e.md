Anthony is one of the world key experts on this topic, and this chapter would not have been possible without him. Besides a preview of his book, he provided a first implementation of the standard concurrency library (see [JustThread]), wrote several articles, and gave valuable feedback, which all helped me to present this topic in what, hopefully, is a useful way. But in addition, I'd like to thank a few other concurrency experts who helped me to write this chapter: Hans Boehm, Scott Meyers, Bartosz Milewski, Lawrence Crowl, and Peter Sommerlad.

The chapter is organized as follows:

+   - First, I introduce various ways to start multiple threads. After both the high-level and the low-level interfaces are introduced, details of starting a thread are presented.
+   - Section 18.4, page 982, offers a detailed discussion of the problem of synchronizing threads. The main problem is concurrent data access.
+   - Finally, various features to synchronize threads and concurrent data access are discussed:
+     - Mutexes and locks (see Section 18.5, page 989), including call_once() ( see Section 18.5.3, page 1000)
+     - Condition variables (see Section 18.6, page 1003)
+     - Atomics (see Section 18.7, page 1012)

# ## 18.1 The High-Level Interface: async() and Futures

For novices, the best starting point to run your program with multiple threads is the high-level interface of the C++ standard library provided by std::async() and class std::future<>:

+   - async() provides an interface to let a piece of functionality, a callable object (see Section 4.4, page 54), run in the background as a separate thread, if possible.
+   - Class future<> allows you to wait for the thread to be finished and provides access to its outcome: return value or exception, if any.

This section introduces this high-level interface in detail, extended by an introduction to class std::shared_future<>, which allows you to wait for and process the outcome of a thread at multiple places.

# ## 18.1.1 A First Example Using async() and Futures

Suppose that we have to compute the sum of two operands returned by two function calls. The usual way to program that would be as follows:

```
func1() + func2()
```

This means that the processing of the operands happens sequentially. The program will first call func1() and then call func2() or the other way round (according to language rules, the order is undefined). In both cases, the overall processing takes the duration of func1() plus the duration of func2() plus computing the sum.