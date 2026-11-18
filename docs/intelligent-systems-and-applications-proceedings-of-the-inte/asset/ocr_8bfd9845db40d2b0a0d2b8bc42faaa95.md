![](bbox=[0.26, 0.08, 0.73, 0.26])

Fig. 5. Overall performance comparison.

4. IDP speeds up the total execution time significantly for three environment. Although the execution time of the slowest DataNode in IDP is slower than some DataNodes in Hadoop environment, they still faster than the others in Hadoop. Figure 5 shows that the average performance of our experiment environment, which was designed to test our algorithm. The Y-axis shows the execution time of completion for map and reduce tasks. We can clearly see that the proposed strategy improve the overall Hadoop performance at least 14.9%. Moreover, when the difference of computing capability between each DataNode get much greater, the performance difference will get much more obvious. Meanwhile, results once again give us that the performance of IDP is analogy to DDP as well as IDP without phase2 is useless.

# 4 Conclusion

In this paper, we propose a data placement strategy, called Innovative Data Placement policy (IDP), which focus on allocation of data blocks, in order to enhance overall Hadoop performance. In the future, we will focus on how to place related data blocks nearby, anticipating that can enhance Hadoop performance more than ever.

# References

+   1. Chia-Wei Lee, Kuang-Yu Hsieh, Sum-Yuan Hsieh, and Hung-Chang Hsiao: A Dynamic Data Placement Policy for Hadoop in Heterogeneous Environments Big Data Research 1, 14–22 (2014)
+   2. B. He, W. Fang, Q. Luo, N. Govindaraju, and T. Wang: Mars: A MapReduce Framework on Graphics Processors. In: Proceedings of the 17th international conference on Parallel architectures and compilation techniques(PACT), pp 260–269 (2008)
+   3. M. Isard, M. Budiu, Y. Yu, A. Birrell, and D. Fetterly: Dryad: distributed data-parallel programs from sequential building blocks. In: Proceedings of the 2nd ACM European Conference on Computer Systems, pp 59–72 (2007)