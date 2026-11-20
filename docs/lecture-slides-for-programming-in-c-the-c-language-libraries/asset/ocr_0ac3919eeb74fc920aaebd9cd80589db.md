+   need to enable sanitizer at compile and link time using `-fsanitize=thread` option for Clang and GCC

+   environment variable `TSAN_OPTIONS` can be set to whitespace-separated list of options to control some sanitizer behavior at run time

+   some sanitizer options include:

+   - strip_path_prefix
+   - verbosity
+   - report_bugs
+   - history_size
+   - suppressions
+   - exitcode

+   for example, to set per-thread history size value to 7, use `TSAN_OPTIONS="history_size=7"`

+   at least some versions of TSan do not detect potential deadlock if it actually happens (although arguably if deadlock happens, probably it will be noticed)