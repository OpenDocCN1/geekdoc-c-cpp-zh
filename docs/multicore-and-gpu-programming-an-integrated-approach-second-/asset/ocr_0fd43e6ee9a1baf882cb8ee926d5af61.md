+   **8.4** Loop-level parallelism .................................... 699

+   8.4.1 Data dependencies ........................................ 701

+   8.4.2 Nested loops ............................................... 711

+   8.4.3 Scheduling ................................................. 712

+   **8.5** Task parallelism ........................................... 716

+   8.5.1 The sections directive ................................... 716

+   8.5.2 The task directive ....................................... 722

+   8.5.3 Task dependencies ........................................ 727

+   8.5.4 The taskloop directive ................................... 731

+   8.5.5 The taskgroup directive and task-level reduction ....... 732

+   **8.6** Synchronization constructs ............................... 739

+   **8.7** Cancellation constructs .................................. 746

+   **8.8** SIMD extensions .......................................... 747

+   **8.9** Offloading to devices .................................... 751

+   8.9.1 Device work-sharing directives ........................... 753

+   8.9.2 Device memory management directives ...................... 758

+   8.9.3 CUDA interoperability .................................... 764

+   **8.10** The loop construct ...................................... 766

+   **8.11** Thread affinity ......................................... 767

+   **8.12** Correctness and optimization issues ..................... 771

+   8.12.1 Thread safety ............................................. 771

+   8.12.2 False-sharing ............................................. 778

+   **8.13** A case study: sorting in OpenMP ......................... 784

+   8.13.1 Bottom-up mergesort in OpenMP ........................... 784

+   8.13.2 Top-down mergesort in OpenMP ............................ 787

+   8.13.3 Performance comparison .................................. 793

+   **8.14** A case study: brute-force encryption cracking, combining MPI and OpenMP .................................... 793

+   Exercises ........................................................ 797

# **CHAPTER 9** High-level multi-threaded programming with the Qt library .................................... 803

+   **9.1** Introduction ............................................... 803

+   **9.2** Implicit thread creation ................................... 804

+   **9.3** Qt’s pool of threads ....................................... 806

+   **9.4** Higher-level constructs – multi-threaded programming without threads! .................................... 808

+   9.4.1 Concurrent map ............................................. 808

+   9.4.2 Map-reduce ................................................. 811

+   9.4.3 Concurrent filter .......................................... 813

+   9.4.4 Filter-reduce .............................................. 815

+   9.4.5 A case study: multi-threaded sorting ....................... 816

+   9.4.6 A case study: multi-threaded image matching ................ 825

+   Exercises ........................................................ 833