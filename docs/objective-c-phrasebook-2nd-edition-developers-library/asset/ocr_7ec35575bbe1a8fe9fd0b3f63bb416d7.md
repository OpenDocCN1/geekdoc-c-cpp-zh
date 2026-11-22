exception was quite fast. It was, however, also unsafe, so the documentation recommended that catching the exception should usually be followed by aborting the program. Exceptions were to be used for semi-graceful abnormal termination, unless they were caught very close to where they were thrown.

With zero-cost exceptions, it costs nothing to enter an exception-handling block. Throwing an exception is very expensive, but safe. This means that you can put `@try` blocks in your code without slowing anything down and throw exceptions whenever something exceptional happens.

If you need compatibility with Apple's 32-bit runtime, it's still a good idea to avoid exceptions; they will add a lot of overhead if you frequently use `@try` blocks.

> **Note:** When using the older-style exceptions, you must be careful to specify `@volatile` for any local variables you need to access after catching the exception. If you don't, they may be restored to the value they held when `setjmp()` was called.