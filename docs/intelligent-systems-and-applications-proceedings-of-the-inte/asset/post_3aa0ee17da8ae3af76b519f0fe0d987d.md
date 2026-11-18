
## 2 Anomalous Behaviors Observed In A Temporal Workflow

There are many papers that considered about the anomalies, and their detection, and the applications in workflow [11, 12], but the temporal factor was little included, i.e. their detection techniques do not detect the abnormal behaviors of the workflow whose processes are associated with execution time specification. In our previous paper [19], we proposed an approach to detect the anomalies in a temporal workflow (TW).

In [19], we proposed a new categorization for artifact anomalies in a temporal workflow. The description about redefined anomalous behaviors is provided below:

### 2.1 Concurrent anomalies:

If two activities for the same artifact are concurrent, the two activities, (W, W) and (K, W) are abnormal obviously, and (K, R) is a potential anomaly since R might be done after K.

### 2.2 Continuous Anomalies:

Two continuous activities are abnormal for the same artifact, if they are (K, K), (K, R), (K, W), and (W, W). [19] Defined four sets CNA1, CNA2, CNA3 and CNA4, contain the anomalies respectively. Each element in these sets contains three tuples. For example, artifact x have two continuous activities (K, K) run in two distinct nodes, m and n, and if only if (x, m, n) is in CNA1.

Besides, the following meanings are defined to help the algorithm description:

- 1. An execution path i.e. EP is a list of LET of the former is less than the LET of the latter in the path. A CEP is an EP whose starting and ending nodes are same as the temporal workflow correspondingly. A set containing all CEPs in TW is called TW's CEP_set.
- 2. A concurrency pair set PS, PS= {(x, y) | x, y are two processes in TW, x!=y, x and y are concurrent}. A full PS i.e. FPS, contains all the concurrency pair set, FPS= {(x,y) | x,y in TW and (x, y)∈}.
- 3. The concurrency process set of a particular process x, CPS(x) = { y | y in TW, x!=y, x and y are concurrent}
- 4. A branch from a split node include all the EP's which have the same starting node, a distinct immediate successors of the split node to the immediate predecessor(s) the corresponding joint node of split node. Two branches with the same split node are named as cs_branches.

However, the detection algorithms presented in [19] deal with the artifact anomalies with no loop control. Besides, there are still some defects. For example, in the algorithm 4-1 in [19], the output expected is FPS (full pair set), but at the end of the algorithm, PS (pair set) was returned, not FPS. Besides, in algorithm 4-3 in [19], the order of two steps at line 5 and 6 needs to be changed, and line 13 and the output need to be corrected and returned.

## 3 Constructing of FPS in a Temporal Workflow

To detect the continuous anomalies in a temporal structured workflow, we need to know the potential execution time of each process, and the corresponding time pair (EST, LET) need to be computed. Algorithm 3-1 is designed to compute the EST and LET of each process, and the AJET of each AND JOINT process (the largest EST among the last processes of the branches entering to AND JOINT [19]). In this algorithm, at the AND JOINT process, we backtrack all the predecessors of the process, and consider about the smallest LET and the largest EST of its predecessors. After this algorithm is completed, we get a new temporal structural workflow including the concurrent processes with their execution time.

### Lemma 3-1:

In Algorithm 3-1, the potential execution time for each kind of process is computed correctly.

### Proof:

Algorithm 3-1 is a pre-order recursive method, and the next calling is done right after the completion of each input process. There are seven types of processes.

For the “Starting process”, we initiate the starting value for the pair time (EST, LET) and re-call this function to check the next process.

For “AND split process”, we can compute its (EST, LET) based on the time pair (MIN, MAX), EST and LET of predecessor. Actually, at this time we got the (EST, LET) of the predecessor, and based on (MIN, MAX), the early starting time of the split process is (the starting time of the predecessor + minimum execution time of predecessor). Moreover, the LET of split process is also the last ending time of its predecessor. Therefore, lines 7 and 8 are executed correctly. Similarly, the time pair (EST, LET) for the “XOR split” is also computed successfully.

For “AND joint process”, each split process has the corresponding joint process, so each joint process has more than one predecessor. Thus, the different predecessors have the different (EST, LET), so we need to check the pair time (EST, LET), and choose the largest one as the time for the joint process. Finally, from lines 12 to 20, the (EST, LET) of the joint process is calculated exactly.

For “XOR joint process”, the computation of LET is similar as that of AND joint process. But, there is only one path chosen in XOR joint process, so the EST of the concurrent process is the minimum of (EST+MIN) values for all immediate predecessors of current process.

```
Algorithm 3-1: Construct PTE in a TW
Input: TW: a temporal workflow, p: a process in TW.
Output: TW: the same as input temporal workflow, but with the EST and LET of each process are computed.
Begin
01 Switch p is {
02 Case “Starting process”:p.EST=0; p.LET=0; TW=Construct PTE in a TW(TW, p.succ);
03 Break;
04 Case “ending process”:{p.EST=p.pre.EST; p.LET=p.pre.LET;};
05 Break;
06 Case “AND split process”:{
07 Case “OR split process”:{
08 p.EST=p.pre.EST + p.pre.MIN;
09 p.LET=p.pre.LET;
10 TW = Construct_PTE_in_a_TW (TW, s));
11 Break;
12 Case “AND joint process”:{
13 Case “(the LET of all p’s predecessors is not “0”)” {
14 If (the largest one in [ x | ∀x=p.pre.EST ] < the smallest one in [ ∀x=p.pre.LET] ) {
15 p.EST = the largest one in [ x | ∀x=p.pre.LET]
16 else p.EST = the largest one in [ x | ∀x=p.pre.EST];
17 p.LET=the largest one in [ x | ∀x=p.pre.LET];
18 TW=Construct_PTE_in_a_TW (TW,p.posts));
19 TW = Construct_PTE_in_a_TW(TW,p.posts);
20 Break;
21 Case “OR split process” : {
22 p.EST=p.pre.EST + p.pre.MIN;
23 p.LET=p.pre.LET;
24 for (p.pre-processors s, do
25 TW=Construct_PTE_in_a_TW (TW, s));
26 Break;
27 Case “OR joint process” : {
28 If (the LET of all p’s predecessors is not “0”) {
29 p.EST= the smallest one in [ x | ∀x=p.pre.LET];
30 p.LET=the largest one in [ x | ∀x=p.pre.LET];
31 TW=Construct_PTE_in_a_TW(TW, p.succ)
32 Break;
33 Case “Activity process” : {p.EST=p.pre.EST+p.pre.MIN;
34 p.LET=p.pre.LET+p.MAX;
35 TW=Construct_PTE_in_a_TW (TW, p.succ)
36 Break;
37 }
38 }
39 Return TW;
End
```

### Fig. 3.1 Algorithm 3-1

For “Activity process”, it is not the starting process, so it has the predecessor, and at that time, we already get the pair time (EST, LET) of that predecessor, so the time for this activity process to occur will be later than EST of its predecessor. Therefore, the early starting time of the current process equals the sum of the EST of the predecessor and its minimum execution time. However, the LET is computed in differently. At line 35, the last ending time (LET) of the current process must be the sum of LET of its predecessor and its maximum execution time because it must be ensured that since its predecessor finished, it must be completed in the maximum execution (MAX) time bound.

For the “ending process”, its time interval (EST, LET) equal to (EST, LET) of its predecessor because when its predecessor is finished this means all processes in the TW are finished too, so in the ending process we do not need to do anything else. Therefore, the (EST, LET) of the ending process can be computed correctly as that at line 4.

In our previous paper [19], we could get all sets of concurrent processes in a workflow. Moreover, in a temporal workflow, we consider about the execution time, and in the short of time interval pair of execution. Two processes are concurrent if and only if the time intervals for both processes are overlapped. Therefore, a process pair
