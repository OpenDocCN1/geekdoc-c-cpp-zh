+   • An explicit list of permitted cores or hardware threads. The list can be in the form of ranges (start:length[:stride]) or in the form of enumerated sets. If the stride is missing, it is assumed to be 1. The numbers correspond to the smallest unit of execution exposed by the execution environment, which is typically a hardware thread. A collection of sets can also be specified by using the format {start : length[:stride]} : repeat : stride2, where the first set is repeated repeat times (including the first one), each time advancing the numbers by stride2. For example:

```
$ export OMP_PLACES="{0},{1},{2}, ..."    # Having each <-
hardware thread as a separate place
$ export OMP_PLACES="{0},{1},{2,3},{4,5}, ..." # Having each <-
core as a separate place
$ export OMP_PLACES="{0:2}:16:2"        # same as the <-
previous line
$ export OMP_PLACES="{0:8:1},{8:8:1},{16:8:1},{24:8:1}" # each <-
socket is a place
$ export OMP_PLACES="{0:8}:4:8"         # same <-
as the previous line
```

The last example is equivalent to the fourth, with the supplied set serving as a template to be repeated four times, with a stride of 8.

+   • An abstract name from the following list:
+     • threads: Each place corresponds to a single hardware thread. For the platform in Fig. 8.14 this setting would mean we have 32 places: {0}, {1}, {2}, ...
+     • cores: Each place corresponds to a single core, possibly supporting multiple hardware threads. For our example we would have 16 places: {0, 1}, {2, 3}, {4, 5}, ....
+     • sockets: Each place corresponds to a CPU socket. This would translate to four places for our example: {0, 1, ..., 7}, {8, 9, ..., 15}, ....
+     • ll_caches: Each place corresponds to the set of cores that share the last level of CPU caches (e.g., L3). If the last level cache is shared by all the cores in a socket, we will get the same places as in the previous setting. In the case of an AMD Epyc Rome processor, which has the L3 cache shared between four cores, we would be getting two places for each octa-core Core Complex Die (CCD) [42].
+     • numa_domains: A place is made up of all the cores that share their closest system memory. This memory has to be at the same distance from them. Some platforms permit different NUMA configurations. For example, AMD's Epyc Rome CPU, with its eight memory channels and multiple CCDs, can be configured in four different ways, from treating the whole CPU as a single NUMA domain of breaking it into two NUMA domains per CCD [42].

The how of the placement can be controlled in a number of ways:

+   • Using the proc_bind clause with a parallel directive. There are three different settings/policies that can be used: