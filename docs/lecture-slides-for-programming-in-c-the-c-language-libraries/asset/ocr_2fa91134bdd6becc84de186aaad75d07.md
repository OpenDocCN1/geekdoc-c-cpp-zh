# Memory Sanitizer (MSan)

+   Memory Sanitizer (MSan) detects reads from uninitialized memory

+   in contrast, ASan cannot detect uninitialized reads

+   currently, MSan only supported by Clang (not GCC)

+   compiler instruments all loads/stores

+   uses bit to bit shadow mapping

+   if not all code instrumented (so that not all stores are observed), false positives can result

+   about 3 to 6 times slowdown

+   about 2 to 3 times memory overhead