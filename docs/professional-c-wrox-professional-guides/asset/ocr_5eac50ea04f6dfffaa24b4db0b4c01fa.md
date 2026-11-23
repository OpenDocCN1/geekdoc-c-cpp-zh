you should draw and update the state of memory as you process each line of code. Even if you see the answer right away, it will let the interviewer know that you're able to draw the state of memory.

Another good way to find out if a candidate understands memory is to ask how pointers and arrays differ. At this point, the differences may be so tacit in your mind that the question catches you off-guard for a moment. If that's the case, skim Chapter 21 again for the discussion.

When answering questions about memory allocation, it's always a good idea to mention the concept of smart pointers and their benefits for automatically cleaning up memory or other resources. You definitely should also mention that it's much better to use STL containers like `std::vector` instead of C-style arrays because the STL containers handle memory management for you automatically.

# CHAPTER 22: MULTITHREADED PROGRAMMING WITH C++

Multithreaded programming is becoming more and more important with the release of multicore processors for everything from servers to consumer computers. Even the latest smartphones have multicore processors. An interviewer might ask you a couple of multithreading questions. C++11 includes a standard threading library, so it's a good idea to know how it works.

# Things to Remember

+   > Race conditions and deadlocks and how to prevent them
+   > The atomic types and atomic operations for possible lock-free programming
+   > std::thread to spawn threads
+   > The concept of mutual exclusion, including the usage of the different mutex and lock classes, to provide synchronization between threads
+   > Condition variables and how to use them to signal other threads
+   > What futures and promises are
+   > Copying and rethrowing of exceptions across thread boundaries

# Types of Questions

Since the multithreading library is only available since C++11, you don't need to expect detailed questions, unless you are interviewing for a specific multithreading programming position.

An interviewer might ask you high-level questions, such as asking you to explain the general concepts behind multithreaded programming. This is a very broad question but allows the interviewer to get an idea of your multithreaded knowledge.

# CHAPTER 23: MAXIMIZING SOFTWARE ENGINEERING METHODS

You should be suspicious if you go through the complete interview process with a company, and the interviewers do not ask any process questions — it may mean that they don't have any process or