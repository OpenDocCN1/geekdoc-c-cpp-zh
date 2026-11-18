# Table 5. Experimental Environment of D

| ID | CPU | RAM | SSD |
|---|---|---|---|
| 1 | Intel(R) Core(TM) i7-4770 CPU @ 3.40GHz | 16GB | 256GB |
| 2 | Intel(R) Core(TM) i7-4770 CPU @ 3.40GHz | 16GB | 128GB |
| 3 | Intel(R) Core(TM) i7-4770 CPU @ 3.40GHz | 16GB | 120GB |
| 4 | Intel(R) Core(TM) i7-4770 CPU @ 3.40GHz | 16GB | 120GB |

**Data Importing** We used two importing methods to compare the import performance in HBase in four different environments. We used for self-generated test file with the file size of 50MB, 100MB, 500MB, and 1000MB. In general the size of data is varied, so in the experiment we generated test data through a random number generation program. Each column stored a Message-Digest Algorithm 5 (MD5) encoded random number to ensure that the length of data content in each column be the same.

+   1. The procedure of the PUT method:
+   First, Add a new test table; second, install the test program in the test environment; third, set up the file to import; and fourth: run the program, as shown in Figure 5.

![](bbox=[0.3, 0.48, 0.7, 0.66])

+   2. The procedure of the Bulkload method
+   First, add a new test table; second, put the file into HDFS; third, execute importTSV program; fourth, execution completed; and last: execution Bulkload to put HFile into HBase, as shown in Figure 6.

**Performance Improvement** In this experiment we investigates the HBase data import performance by using different methods and varied data sizes. We performed this experiment on four environments and used files in the CSV format and of 50 MB, 100 MB, 500 MB, and 1000 MB to measure time cost for data