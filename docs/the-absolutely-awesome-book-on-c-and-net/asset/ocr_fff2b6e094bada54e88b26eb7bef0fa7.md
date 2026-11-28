# Q61. How to create a New Thread and manage its Lifetime?

While writing new code today, you should avoid managing threads manually because there are better alternatives available (you can read more about these alternatives in the next chapter 62 – “What abstractions for multithreaded programming are provided by the .NET framework?”).

Nevertheless, there’s still a lot of legacy code that uses the Thread class directly and understanding it can prove useful if you ever need to maintain such code.

.NET applications run on a single thread by default.

Additional threads can be spawned to allow processing in parallel. The operating system is responsible for scheduling these threads to be executed by the available CPU cores.

When creating a new thread, a delegate must be passed to the constructor. Two different signatures are valid for the delegate.

A simpler version of the thread delegate accepts no parameters: