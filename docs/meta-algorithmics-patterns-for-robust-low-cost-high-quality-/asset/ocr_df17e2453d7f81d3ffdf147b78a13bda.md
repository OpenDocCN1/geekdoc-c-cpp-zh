Table 4.2 Subimage formation and reversal (splitting and rejoining) impact on throughput for image filtering applications. Overhead is relative to the timing required for loading and unloading the original image. Based on the timing data generated, most of the overhead is due to repetitive access to memory

| N | B = (N - 1)/2 | S = 200 | S = 100 | S = 50 | S = 25 |
|---|---|---|---|---|---|
| 3 | 1 | 1.01 | 1.02 | 1.06 | 1.15 |
| 5 | 2 | 1.01 | 1.02 | 1.06 | 1.15 |
| 7 | 3 | 1.01 | 1.02 | 1.06 | 1.15 |
| 9 | 4 | 1.01 | 1.02 | 1.06 | 1.15 |
| 11 | 5 | 1.01 | 1.02 | 1.06 | 1.15 |

This improved performance is due to the efficiency, in terms of higher relative throughput, of processing smaller images (for further illustration of this trend, please see Table 5.6 and the discussion around it), and is given in Table 4.3.

Table 4.3 accounts for the improved processing time that occurs even if the planned parallelism were not to take place. However, the main purpose in breaking up the task into subtasks is to perform processing in parallel on each task. The impact of this processing approach is given in Table 4.4. Here, the processing time is simply divided by the relative number of parallel tasks that are performed simultaneously. Thus, smaller images (e.g., S = 25) have substantial gain in throughput—corresponding to reduced relative processing time. This increased throughput is consistent with the modified version of Amdahl's law introduced in Section 2.3.2.

Taking into account the performance values of Tables 4.1, 4.2, and 4.4—corresponding to “subimage convolution overhead ratio,” “subimage formation and reversal overhead,” and “relative processing time,” respectively—Table 4.5 shows the overall expected performance for the combinations of (N,S) investigated. The sum of (subimage convolution overhead ratio - 1.0) + (subimage formation and reversal overhead) + (relative processing time) is used to

Table 4.3 Relative processing time for each image. Times are computed by summing up the processing time for each subimage multiplied by the number of subimages. Further performance improvement, of course, is obtained using parallel processing (see Table 4.4). In addition to smaller subimages. This table illustrates the contribution of structural reframing on the improved throughput

| N | B = (N - 1)/2 | S = 200 | S = 100 | S = 50 | S = 25 |
|---|---|---|---|---|---|
| 3 | 1 | 0.94 | 0.87 | 0.83 | 0.81 |
| 5 | 2 | 0.94 | 0.87 | 0.83 | 0.82 |
| 7 | 3 | 0.94 | 0.88 | 0.84 | 0.82 |
| 9 | 4 | 0.94 | 0.88 | 0.84 | 0.83 |
| 11 | 5 | 0.95 | 0.89 | 0.85 | 0.83 |