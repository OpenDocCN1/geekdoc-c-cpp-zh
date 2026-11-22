# 13: objects and memory

This chapter focused on a very specific but quite important topic, that is memory management in the Object Pascal language. The language and its runtime environment offer a rather unique solution, which is in-between C++ style manual memory management and Java or C# garbage collection.

The reason for this in-between approach is it helps avoiding most of the manual memory managements hassles (but clearly not all), without the constraints and the problems caused by garbage collection, from extra memory allocation to non-deterministic disposal.

> note I have no particular intention of delving into the problems of GC (Garbage Collection) strategies and how they are implemented in the various platforms. This is more of a research topic. What is relevant is that on constrained devices like mobile ones, GC seems to be far from ideal, but some of the same issues apply on every platform.

What makes things a little extra complicated in Object Pascal, though, is that fact that the traditional desktop compilers and the more recent mobile compilers diverge in their core memory management model, the former being more “manual”