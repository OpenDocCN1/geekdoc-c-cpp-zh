
be used as the input of Algorithm 4-2 to construct the new TCEP_set. Finally, these results will be applied into Algorithm 5-5 in [19] to detect artifact anomaly.

```
Algorithm 5-1: Acyclic_transformation
Input: TW, the node p of TW
Output: new TW with branch structure, no loop inside
Begin:
01. Switch p in {
02. Case "The startingprocess"
03. For each of p's successor, s do
04. TW= Acyclic_transformation(TW, s);
05. Break;
06. Case "The endingprocess"
07. TW= Acyclic_transformation(TW, the starting node p);
08. Break;
09. Case "XOR split process"
10. For each of p's successor, s do
11. TW= Acyclic_transformation(TW, s);
12. Break;
13. Case "AND split process"
14. For each of p's successor, s do
15. TW= Acyclic_transformation(TW, s);
16. Break;
17. Case "XOR joint process"
18. For each of p's successor, s do
19. TW= Acyclic_transformation(TW, s);
20. Break;
21. Case "AND joint process"
22. For each of p's successor, s do
23. TW= Acyclic_transformation(TW, s);
24. Break;
25. Case "The startingprocess of the loop" {
26. Let i=min_turn;
27. Let j=0;
28. For(i=0; turn <= max_turn; i++)
29. For(j=i+j<=i+1){
30. For(each process in the original loop){
31. Instantiate a new element instead of the current node;
32. Construct the path of new element, named z_i and copy
33. the data into node z_i in according to the original
34. element in the loop};
35. TW= Acyclic_transformation(TW, the ending node of the loop);
36. Break;
37. }
38. Return TW;
End
```

Fig. 5.1 Algorithm 5-1

Obviously, the timing of detection is reduced because the number of processes added in Algorithm 5-2 is no more than two times of number of the original nodes. Since the input of processes does not increase in order, the time complexity of the detection algorithm 5-5 in [19] is not changed. Besides, the number of artifact anomalies detected in structure as Fig. 1.3 may be improved based on the (EST, LET) and the rest iterations of processes are stored in the empty process.

```
Algorithm 5-2: Simplified_loop_transformation
Input: TW: the node p of TW
Output: new TW with simplified structure of the loop
Region:
01. Switch p in {
02. Case "The startingprocess"
03. For each of p's successor, s do
04. TW = Simplified_loop_transformation (TW, s);
05. Break;
06. Case "The endingprocess"
07. TW = Simplified_loop_transformation (TW, the starting node p);
08. Break;
09. Case "XOR split process"
10. For each of p's successor, s do
11. TW = Simplified_loop_transformation (TW, s);
12. Break;
13. Case "AND split process"
14. For each of p's successor, s do
15. TW = Simplified_loop_transformation (TW, s);
16. Break;
17. Case "XOR joint process"
18. For each of p's successor, s do
19. TW = Simplified_loop_transformation (TW, s);
20. Break;
21. Case "AND joint process"
22. For each of p's successor, s do
23. TW = Simplified_loop_transformation (TW, s);
24. Break;
25. Case "The startingprocess of the loop" {
26. Let i=min_turn;
27. Let MIN_path=0, MAX_path=0;
28. Let min_turn_in_empty=0; max_turn_in_empty=0;
29. Let k=0;
30. While(k=0) do {
31. For(i=[j-1]; j-1} {
32. For each element in the original loop{
33. Instantiate a new element;
34. Construct the path of new element, named zk and copy the
35. data into each node in zk according to the original element in the loop
36. Min_path=Min_path + element.MIN;
37. Max_path=Max_path + element.MAX;
38. k=k-1; }}
39. If(i=0) {
40. Construct an empty path with no process inside;
41. Add an empty path that contain the minimum and maximum
42. time of the rest iterative time of the process in the loop
43. If(min_turn_in_empty == 0) {
44. min_turn_in_empty=min_turn;
45. empty.MIN=min_turn_in_empty * Min_path;}
46. Else{
47. min_turn_in_empty=min_turn-1;
48. empty.MIN=min_turn_in_empty * Min_path;
49. max_turn_in_empty=max_turn - 2;
50. empty.MAX=max_turn_in_empty * Max_path;
51. TW=Simplified_loop_transformation (TW, the p's successor);
52. Break;
53. Return TW;
End
```

Fig. 5.2 Algorithm 5-2

## 6 Conclusion and Future Works

The analysis of artifact operations based on a temporal workflow can be applied further to help improve the development of business process and also to provide better services. The main contribution of this paper is the detection of continuous anomalies in a TS workflow along with the loop structure. To accomplish this goal first we convert the workflow's loop into an XOR split structure with (max_turn – min_turn+1) branches. Thus the resulting structure has more number of branches and many more number of processes so the detection is more complicated and takes much more time. To simplify the detection process, loop can be transformed into a simple XOR split structure which contain 2 or 3 branches, where the former contains one and two iterations respectively and the later contain one empty branch and one empty process of after the joint process. The empty process is associated with MIN and MAX execution time intervals which are calculated by using the execution intervals of the processes inside the loop and min_turn and max_turn values of the loop. Hence, the simplified transformation has fixed number of branches and adds no more than that twice of the number of original nodes. Correspondingly, the time complexity of detection does not increase compared with the original algorithms for acyclic workflow.

However, the algorithms in the paper are not well concerned with effectiveness for concurrent anomalies. The useful interpretations of anomalies detected are not studied either. Furthermore, our future work will also include the detection of concurrent anomalies for TS workflow and testing techniques based on workflow anomalies.

## References

- 1. H. Zhuge, T.Y. Cheung, and H.K. Pung. 2001. A Timed Workflow Process Model, Journal of Systems and Software, Vol. 55 Issue 2, pp. 231-243.
- 2. N. R. Adam, V. Atluri, and W.-K. Huang. 1998. Modeling and Analysis of Workflows Using Petri Nets, Journal of Intelligent Information Systems, Vol. 10, Issue 2, pp. 131-158.
- 3. W. M. P. van der Aalst and A. H. M. ter Hofstede. 2000. Verification of Workflow Task Structures: A Petri-net Approach, Information System, Vol. 25, Issue 1, pp. 43-69.
- 4. W. M. P. van der Aalst, K.M. van Hee and R.A. van der Toorn, 1999. Adaptive Workflow: An Approach Based on Inference, the Proceeding of the Workshop on Intelligent Workflow and Process Management, New York: Springer, pp. 300-345.
- 5. B. Kiepuszewski, A.H.M. ter Hofstede and C. Bussler. 2000. On Structured Workflow Modelling, Lecture Notes in Computer Science, Vol. 1789, pp. 431-445.
- 6. J. Eder, E. Panagos, H. Pozewaunig, and M. Rabinovich, 1999, Time Management in Workflow Systems, the Proceedings of International Conference on Business Information Systems, pp. 266-280.
- 7. J. Eder, E. Panagos, and M. Rabinovich, 1999, Time Constraints in Workflow Systems, Lecture Notes in Computer Science, Vol. 1626, pp. 286-300
- 8. O. Marjanovic, 2000, Dynamic Verification of Temporal Constraints in Production Workflows, the Proceedings of the 11th Australian Database Conference, pp. 74-81.
- 9. J. Li, Y. Fan, and M. Zhou, 2004, Performance Modeling and Analysis of Workflow, IEEE Trans. on Systems, Man, and Cybernetics - Part A: Systems and Humans, Vol. 34, Issue 2, pp.229-242.
- 10. Chen, and Y. Yang, 2008, Temporal Dependency based Checkpoint Selection for Dynamic Verification of Fixed-time Constraints in Grid Workflow Systems, the Proceedings of the 30th International Conference on Software Engineering, pp. 141-150.
- 11. S. Sadiq, M. E. Orlowska, W. Sadiq, and C. Foulger, 2004, Data Flow and validation in workflow Modelling, the Proceedings of the 15th Conference on Australasian Database, Vol. 27, pp. 207-214.
- 12. F.J. Wang, C.J. Liu, and H.J. Hsu, 2006, Analyzing Inaccurate Artifact Usages in a Workflow Schema, the Proceedings of the 30th Annual International Computer Software and Application Conference, Vol. 2, pp. 109-114.
- 13. C.L. Hsu, H.J. Hsu and F.J. Wang, 2007, Analyzing Inaccurate Artifact Usages in Workflow Specifications, IET Software, Vol. 1, Issue 4, pp. 185-205.
- 14. C.-H. Wang and F.J. Wang, 2009, Detecting Artifact Anomalies in Business Process Specification Language, IET Software, Vol. 3, Issue 2, pp. 102-116.
- 15. H.J. Hsu, and F.J. Wang, 2009, Using Artifact Flow Diagrams to Model Artifact Usage Anomalies, the Proceedings of 33rd Annual IEEE International Computer Software and Applications Conference, Vol. 2, pp.275-280.
- 16. H. Li, and Y. Yang, 2005, Dynamic Checking of Temporal Constraints for Concurrent Workflows, Electronic Commerce Research and Applications Vol.4, pp. 124-142.
- 17. H. Loung and W.W. Si, 2009, Temporal Exception Prediction for Loops in Resource Constrained Workflows, the Proceedings of 6th IEEE International Conference on e-Business Engineering, pp.310-315.
- 18. J. F. Allen, 1983, Maintaining knowledge about temporal intervals, Communication of the ACM, Vol. 26, Issue 11, pp.832-843.
- 19. F. J. Wang, and Parameswari, M. 2014, Analyzing Artifact Anomalies in a Temporal Structural Workflow for SBS, submitted to the 8th IEEE International Workshop Quality-Oriented Reuse of Software (IEEE QUoS 14).
