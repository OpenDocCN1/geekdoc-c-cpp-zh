+   - on Linux systems, information on processor can be found in /proc/cpuinfo

+   - level of processor support for vector operations can be determined by checking for various processor flags/features in this file

+   - on Intel x86/x86-64 systems, look for flags/features:
+     - mmx, sse, sse2, sse3, sse4_1, sse4_2, avx, avx2

+   - on ARM systems, look for flags/features:
+     - neon