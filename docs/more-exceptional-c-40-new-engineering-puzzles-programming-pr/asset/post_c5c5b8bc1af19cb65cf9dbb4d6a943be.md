
releasing locks, far more so than could be reasonably expected from the locking performed by our own code. So where was all the locking coming from?

Curious, we investigated further and finally unearthed the problem. A few minutes of digging through the library's source showed that this vendor, like many others, had used the COW optimization in its implementation of basic_string. Naturally, we were using standard C++ strings widely instead of C-style char*'s, and nearly every string operation was causing a lock to be acquired and released.

We took a few minutes to whip up a ten-line sample program that did some reasonable string manipulation in a timed loop. It ran 34 times slower under the multithreaded build of that library than it did under the single-threaded build. We reported the problem, but as far as I know, that library still uses COW today—and an unnecessarily inefficient implementation of COW at that. The vendor's name doesn't matter, because until recently all the most popular implementations of basic_string on Windows and other platforms used COW. Not all COW-based implementations are this inefficient, but some are.

The good news is that, as I write this in 2001, I can finally report that our industry as a whole seems to be shifting away from COW implementations of basic_string. Increasingly, newer versions of compilers are shipping C++ standard libraries that include only non-copy-on-write strings. This is good news, and it's mainly because we as programmers are increasingly writing multithreaded applications and noticing the problems, and writing articles about those problems, and the vendors have noticed. It is in the vendors' interests to give us fast tools, where "fast" means "fast in the way we are using them," and today that has come to mean fast in multithreaded environments.

The bad news is that, alas, not all vendors have yet moved to non-COW strings. Your natural next question should therefore be:

## "Am I Affected?"

If you're using libraries built for possible multithreaded use and performance matters to you, you can and should do the same thing we did. Run profiles of your code to determine the data structures you use most. Do this by member function hit count, not necessarily by time spent in the function. Create sample programs that manipulate those data structures in a loop, and time those programs running with single- and multithreaded versions of the corresponding libraries. If there's a substantial difference, tell your vendor, especially if you can tell from the size of the difference whether it's less efficient than it needs to be.

Library implementers are generally reasonable people. Certainly, all those I've met are. It's their business to provide the highest-quality code to their customers. If there's a competitive advantage they can gain over other library vendors, they're usually happy to hear about it and provide it. Getting rid of COW implementations falls into the “good optimizations,” category in most cases (and general-purpose libraries care most about “most cases”).

So why have COW and similar “optimizations” been so prevalent historically? Probably the biggest reason is inertia and the weight of years. COW has traditionally been a common optimization for decades. Even at the end of the 1990s, despite the volume of trade press about multithreaded code, it was far from clear how much we as an industry were really writing multithreaded business applications. That is finally changing. Now that it is becoming clearer to library vendors that a significant portion of their customers are using multithreaded builds of their libraries, a few major vendors have already decided to abandon possible false optimizations like copy-on-write. To me, and to many, this is a Good Thing. It is to be hoped that the rest of the vendors will follow suit.

The performance penalty COW exacts in a multithreaded program can be startling. Remember, though, the problem isn’t just with COW. Any shared-information optimization that joins two objects in some way “under the covers” will have the same problems.

## Summary

There’s nothing wrong with optimizing complex data structures. The bad news is that some very common optimization methods actually aren’t always optimizations at all, and can exact performance penalties that will get more noticeable as more of us write multithreaded programs or share libraries with others who do—especially when the libraries are written needlessly inefficiently because of inexperience with thread safety issues.

The good news is that other optimizations can give the same effect, but don’t have performance impacts in multithreaded mode. For example, in C++, providing optimized custom allocators via a custom operator new() is usually a good way to deal with memory allocation performance issues. For strings, in particular, the small-string optimization (storing small strings inside the String object itself rather than in a separate buffer), delivers solid performance results time after time, avoiding memory allocations entirely for strings below a threshold size.

The trick is to use a true optimization, not a false optimization that, often unintentionally, optimizes library code only for single-threaded use.

This page intentionally left blank

## Appendix B: Test Results for Single-Threaded versus Multithread-Safe String Implementations

This appendix contains supplementary details for Item 16 and Appendix A. The test harness source code can be downloaded via a link on this book's Web page at http://www.gotw.ca/publications/mxc++.htm, if you'd like to try it on your system.

### Approach

To assess COW, I performed measurements of three kinds of functions:

- Copying (where COW shines, its raison d'être)
- Mutating operations that could trigger reallocation (represented by Append(), which gradually lengthens; this is to make sure any conclusions drawn can take into account periodic reallocation overhead due to normal string use)
- Possibly-mutating operations that do not change length enough to trigger reallocation, or that do not actually mutate the string at all (represented by operator[]()

It turns out that the last two both incur a constant (and similar within about 20%) cost per operation, and can roughly be considered together. Assuming for simplicity that mutating-and-extending operations, such as Append() (235ms overhead), and possibly-mutating operations like operator[]() (280ms overhead), will be about equally frequent, the COW_AtomicInt overhead for mutating and possibly-mutating operations is about 260ms per 1,000,000 operations in this implementation.

Finally, for each of 2(a) and 2(b), I first used the data shown under Raw Measurements below to hand-calculate a rough prediction of expected relative performance, then ran the test to check actual performance.

### Summary for Case 2(a):

### Prediction

| COW_AtomicInt Cost | Plain Cost |
|---|---|
| 1M shallow copies and dtors 400 | 1M deep copies and dtors 1600 |
| 667K mutations ??? | ??? |
| 667K deep copies 1060 | |
| extra overhead on 667K deep copies ??? | |
| extra overhead on 667K mutations 175 | |
| 1635+ | 1600+ |

### Test

(program that makes copies in a tight loop, and modifies 33% of them with a single Append and another 33% of them with a single op[])

Running 1000000 iterations with strings of length 50:

- Plain_FastAlloc 642ms copies: 1000000 allocs: 1000007
- Plain 1726ms copies: 1000000 allocs: 1000007
- COW_Unsafe 1629ms copies: 1000000 allocs: 666682
- COW_AtomicInt 1949ms copies: 1000000 allocs: 666682
- COW_AtomicInt2 1925ms copies: 1000000 allocs: 666683
- COW_CritSec 10660ms copies: 1000000 allocs: 666682
- COW_Mutex 33298ms copies: 1000000 allocs: 666682

### Summary for Case 2(b):

### Prediction

| COW_AtomicInt Cost | Plain Cost |
|---|---|
| 1M shallow copies and dtors 400 | 1M deep copies and dtors 1600 |
| 1.5M mutations ??? | ??? |
| 500K deep copies extra overhead on 500K deep copies 800 | |
| extra overhead on 1.5M mutations ??? | |
| 390 1590+ | 1600+ |
