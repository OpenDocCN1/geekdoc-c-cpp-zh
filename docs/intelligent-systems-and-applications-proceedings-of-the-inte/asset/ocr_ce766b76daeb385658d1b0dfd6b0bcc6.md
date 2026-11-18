# 2 Anomalous Behaviors Observed In A Temporal Workflow

There are many papers that considered about the anomalies, and their detection, and the applications in workflow [11, 12], but the temporal factor was little included, i.e. their detection techniques do not detect the abnormal behaviors of the workflow whose processes are associated with execution time specification. In our previous paper [19], we proposed an approach to detect the anomalies in a temporal workflow (TW).

In [19], we proposed a new categorization for artifact anomalies in a temporal workflow. The description about redefined anomalous behaviors is provided below:

# 2.1 Concurrent anomalies:

If two activities for the same artifact are concurrent, the two activities, (W, W) and (K, W) are abnormal obviously, and (K, R) is a potential anomaly since R might be done after K.

# 2.2 Continuous Anomalies:

Two continuous activities are abnormal for the same artifact, if they are (K, K), (K, R), (K, W), and (W, W). [19] Defined four sets CNA1, CNA2, CNA3 and CNA4, contain the anomalies respectively. Each element in these sets contains three tuples. For example, artifact x have two continuous activities (K, K) run in two distinct nodes, m and n, and if only if (x, m, n) is in CNA1.

Besides, the following meanings are defined to help the algorithm description:

+   1. An execution path i.e. EP is a list of LET of the former is less than the LET of the latter in the path. A CEP is an EP who's starting and ending nodes are same as the temporal workflow correspondingly. A set containing all CEPs in TW is called TW's CEP_set.

+   2. A concurrency pair set PS, PS= {(x, y) | x, y are two processes in TW, x!=y, x and y are concurrent}. A full PS i.e. FPS, contains all the concurrency pair set, FPS= {(x,y) | x,y in TW and (x, y)eps}.

+   3. The concurrency process set of a particular process x, CPS(x) = { y | y in TW, x!=y, x and y are concurrent}

+   4. A branch from a split node include all the EP's which have the same starting node, a distinct immediate successors of the split node to the immediate predecessor(s) the corresponding joint node of split node. Two branches with the same split node are named as cs_branches.

However, the detection algorithms presented in [19] deal with the artifact anomalies with no loop control. Besides, there are still some defects. For example, in the algorithm 4-1 in [19], the output expected is FPS (full pair set), but at the end of the algorithm, PS (pair set) was returned, not FPS. Besides, in algorithm 4-3 in [19],