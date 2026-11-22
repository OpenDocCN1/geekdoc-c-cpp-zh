+   7.2 Thrust Overview . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 180

+   7.3 Rth . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 180

+   7.4 Skipping the C++ . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 181

+   7.5 Example: Finding Quantiles . . . . . . . . . . . . . . . . . . . . . . . 181

+   7.5.1 The Code . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 181

+   7.5.2 Compilation and Timings . . . . . . . . . . . . . . . . . . . . . . . 183

+   7.5.3 Code Analysis . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 183

+   7.6 Introduction to Rth . . . . . . . . . . . . . . . . . . . . . . . . . . . 186

# 8 The Message Passing Paradigm . . . . . . . . . . . . . . . . . . . . . . . 189

+   8.1 Message Passing Overview . . . . . . . . . . . . . . . . . . . . . . . . 189

+   8.2 The Cluster Model . . . . . . . . . . . . . . . . . . . . . . . . . . . . 190

+   8.3 Performance Issues . . . . . . . . . . . . . . . . . . . . . . . . . . . 191

+   8.4 Runpi . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 191

+   8.4.1 Installation and Execution . . . . . . . . . . . . . . . . . . . . . . 192

+   8.5 Example: Pipelined Method for Finding Primes . . . . . . . . . . . . . 193

+   8.5.1 Algorithm . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 194

+   8.5.2 The Code . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 195

+   8.5.3 Timing Example . . . . . . . . . . . . . . . . . . . . . . . . . . . . 198

+   8.5.4 Latency, Bandwidth and Parallelism . . . . . . . . . . . . . . . . . . 199

+   8.5.5 Possible Improvements . . . . . . . . . . . . . . . . . . . . . . . . 199

+   8.5.6 Analysis of the Code . . . . . . . . . . . . . . . . . . . . . . . . . 200

+   8.6 Memory Allocation Issues . . . . . . . . . . . . . . . . . . . . . . . . 203

+   8.7 Message-Passing Performance Subtleties . . . . . . . . . . . . . . . . . 204

+   8.7.1 Blocking vs. Nonblocking I/O . . . . . . . . . . . . . . . . . . . . . 204

+   8.7.2 The Dreaded Deadlock Problem . . . . . . . . . . . . . . . . . . . . . 205