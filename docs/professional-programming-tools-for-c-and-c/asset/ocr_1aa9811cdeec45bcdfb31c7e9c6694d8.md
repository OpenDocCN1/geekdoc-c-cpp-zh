# Why Use Assertions

+   - Test your logical assumptions when writing code, and catch incorrect or unexpected state.
+   - In-code assertions are very time-effective and flexible to write during coding.
+   - If the program crashes it forces you to get the problem fixed right away. Fixing bugs before writing more code is always a good habit for quality of work.
+   - Continuing a program with out-of-control state can lead to very complex bugs later in execution, that take longer to diagnose.
+   - They are especially helpful when learning, for testing your assumptions about how things actually work, getting each concept right before moving on.
+   - Can be removed from release builds. In C or C++ define NDEBUG to remove all the assertions from a build.
+   - Can catch unexpected changes elsewhere in the code that break your code at a later time.
+   - When used aggressively, can be used as an alternative technique to formal test programs and test-driven development (TDD). This can be very handy for tests in code that is iterated on and changes frequently, where updating formal test frameworks would slow you down.