# # Summary

Before ARC, you had to manually take care of memory management for the objects you created. In this chapter, you find a brief overview of how memory management is implemented with reference counting as well as a discussion of how ARC automates that process for you.

# # Q&A

Q. What are the most common problems that result from manual reference counting?
A. Memory leaks and app crashes are the most common problems that result from manual reference counting. Be thankful for ARC!

Q. Why should you think twice about converting existing code to ARC?
A. Because constructs such as retain, release, and dealloc are not allowed under ARC, you may break existing code.

# # Workshop

# # Quiz

+   1. Why are the Cocoa coding conventions so important with ARC?
+   2. What is the difference between garbage collection and reference counting?

# # Quiz Answers

+   1. The initial verb in a method name (alloc, init, new, or copy) triggers ARC to retain an object.
+   2. Garbage collection is a process that runs at runtime. Reference counting is implemented when the code is written and compiled. Its effects are seen at runtime.

# # Activities

Adding ARC to an existing Xcode project can break it, as pointed out in this hour. However, it is worth your time to experiment with an old project to see how much damage is done. There are projects that have little damage by adopting ARC. These can be projects that you (or someone else) might have written when you were first starting out. If a project totally ignores memory management, it might leak like a sieve, but for some small projects that doesn’t matter. In a case such as that, moving to ARC plugs the leaks with minimal effort on your part. Just remember: When you switch the ARC settings, clean your project before rebuilding it. And, of course, work in a copy of the code.