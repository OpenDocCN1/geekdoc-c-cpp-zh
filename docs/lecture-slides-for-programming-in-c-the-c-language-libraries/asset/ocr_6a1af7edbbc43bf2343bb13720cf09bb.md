# Thread Sanitizer (TSan)

+   - Thread Sanitizer (TSan) detects data races and deadlocks
+   - supported by Clang and GCC
+   - compiler instruments code to intercept all loads/stores
+   - run-time library provides malloc replacement, intercepts all synchronization, and handles loads/stores
+   - does not instrument prebuilt libraries and inline assembly
+   - about 4 to 10 times slower
+   - about 5 to 8 times more memory
+   - only supported on 64-bit Linux