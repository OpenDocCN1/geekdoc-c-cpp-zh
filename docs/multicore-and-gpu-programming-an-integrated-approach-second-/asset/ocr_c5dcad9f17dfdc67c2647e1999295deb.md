+   5.22 The Boost.MPI library . . . . . . . . . . . . . . . . . . . . . . . . . . 336
+   5.22.1 Blocking and non-blocking communications . . . . . . . . . . . . . . 337
+   5.22.2 Data serialization . . . . . . . . . . . . . . . . . . . . . . . . . . 342
+   5.22.3 Collective operations . . . . . . . . . . . . . . . . . . . . . . . . 345
+   5.23 A case study: diffusion-limited aggregation . . . . . . . . . . . . . . 349
+   5.24 A case study: brute-force encryption cracking . . . . . . . . . . . . . 355
+   5.25 A case study: MPI implementation of the master–worker pattern . . . . 361
+   5.25.1 A simple master–worker setup . . . . . . . . . . . . . . . . . . . . 361
+   5.25.2 A multi-threaded master–worker setup . . . . . . . . . . . . . . . . 369
+   Exercises . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 384

# **CHAPTER 6 GPU programming: CUDA** . . . . . . . . . . . . . . . . . . . . 389

+   6.1 Introduction . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 389
+   6.2 CUDA's programming model: threads, blocks, and grids . . . . . . . . 392
+   6.3 CUDA's execution model: streaming multiprocessors and warps . . . . . 398
+   6.4 CUDA compilation process . . . . . . . . . . . . . . . . . . . . . . . 401
+   6.5 Putting together a CUDA project . . . . . . . . . . . . . . . . . . . . 406
+   6.6 Memory hierarchy . . . . . . . . . . . . . . . . . . . . . . . . . . . 409
+   6.6.1 Local memory/registers . . . . . . . . . . . . . . . . . . . . . . . 416
+   6.6.2 Shared memory . . . . . . . . . . . . . . . . . . . . . . . . . . . 417
+   6.6.3 Constant memory . . . . . . . . . . . . . . . . . . . . . . . . . . 426
+   6.6.4 Texture and surface memory . . . . . . . . . . . . . . . . . . . . . 433
+   6.7 Optimization techniques . . . . . . . . . . . . . . . . . . . . . . . 433
+   6.7.1 Block and grid design . . . . . . . . . . . . . . . . . . . . . . . 433
+   6.7.2 Kernel structure . . . . . . . . . . . . . . . . . . . . . . . . . . 445
+   6.7.3 Shared memory access . . . . . . . . . . . . . . . . . . . . . . . 453
+   6.7.4 Global memory access . . . . . . . . . . . . . . . . . . . . . . . 462
+   6.7.5 Asynchronous execution and streams: overlapping GPU memory transfers and more . . . . . . . . . . . . . . . . . . . . . . . . . . . . 474
+   6.8 Graphs . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 482
+   6.8.1 Creating a graph using the CUDA graph API . . . . . . . . . . . . . . 483
+   6.8.2 Creating a graph by capturing a stream . . . . . . . . . . . . . . . . 489
+   6.9 Warp functions . . . . . . . . . . . . . . . . . . . . . . . . . . . . 492
+   6.10 Cooperative groups . . . . . . . . . . . . . . . . . . . . . . . . . 501
+   6.10.1 Intrablock cooperative groups . . . . . . . . . . . . . . . . . . . 501
+   6.10.2 Interblock cooperative groups . . . . . . . . . . . . . . . . . . . 514
+   6.10.3 Grid-level reduction . . . . . . . . . . . . . . . . . . . . . . . 519
+   6.11 Dynamic parallelism . . . . . . . . . . . . . . . . . . . . . . . . . 523
+   6.12 Debugging CUDA programs . . . . . . . . . . . . . . . . . . . . . . 527
+   6.13 Profiling CUDA programs . . . . . . . . . . . . . . . . . . . . . . . 529
+   6.14 CUDA and MPI . . . . . . . . . . . . . . . . . . . . . . . . . . . . 533
+   6.15 Case studies . . . . . . . . . . . . . . . . . . . . . . . . . . . . 539
+   6.15.1 Fractal set calculation . . . . . . . . . . . . . . . . . . . . . . 540