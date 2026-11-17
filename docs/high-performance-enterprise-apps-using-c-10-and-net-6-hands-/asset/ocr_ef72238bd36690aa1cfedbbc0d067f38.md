# Disadvantages of caching

Some disadvantages of caching include:

+   - **Corruption**: When caches are corrupted, which can happen, applications such as browsers can crash or display data incorrectly.
+   - **Performance**: When caches get too large, they cause performance to degrade and consume memory that other applications might need
+   - **Outdated information**: Sometimes, an app cache displays old or outdated information, which causes the application to glitch or returns misleading information.

# Caching mistakes

The following are some common problems occurring when implementing a cache:

+   - **Source of truth**: By implementing caching, the program no longer reads from the application's source of truth. This causes possible unexpected results in the data. Every read or write to a piece of cached data is potentially subject to not match with the source of the truth and must be taken into account when debugging.
+   - **Perspective-dependent values**: One of the most common caching mistakes is caching perspective-dependent values and serving them to the wrong users that have a different perspective. This leads to potentially serious privacy and security issues.
+   - **Different behavior expectations**: With caching, new race conditions are potentially possible; for example, items can unexpectedly expire from the cache. Objects that are cached depend on access patterns that may vary, so when issues appear, it is not obvious how to reproduce the problems and fix them.
+   - **Access patterns**: When access patterns change, the performance also changes. This increases cache misses; thus, latency increases, and throughput drops.

# Cache replacement policies

Cache replacement policies, also called cache algorithms or cache replacement algorithms, are optimizing instructions that applications can use to manage a