
and W=5). Accordingly, the a11 values for statements 1–4 are changed to 3.2, 2.4, 3.2, and 1.6, respectively. The a01 values can be computed by using a similar weight sum, or we can simply use the total number of failed tests minus a11.

In Table 3, we describe the algorithm of our proposed approach:

- TC is the set of all test cases devised for the program being tested;
- TCn is a subset of TC;
- TP is the set of passed test cases;
- TF is the set of failed test cases;
- TFn is a subset of TF and contains one failed test case;

```
Table 3 Algorithm of proposed approach
1: Run all test cases in TC
2: while TF is not empty do
3:   for n=1 to N do
4:   TCn = TFn U TP
5:     Classifying TFn to single or multiple faults
6:     Weighting to TFn according to classifying result
7:   end for
8:   Perform fault localization for each test cases in TF
9:   Re-run all test cases in TC
10: end while
```

In order to evaluate and compare the effectiveness of our proposed technique, we investigated the following research questions:

- RQ1. How effective is our proposed weighting technique compared to existing (unweighted) approaches?
- RQ2. Is there any dependency between the performance of the proposed weighting technique and different subject programs?
- RQ3. Is there any dependency between the performance of the proposed weighting technique and different ranking metrics?
- RQ4. Do different weighting parameters affect the result? What is the optimal threshold parameter?

## 4 Experimental Setup

This section presents the experimental setup for the empirical study.

### 4.1 Subject programs

Our empirical study involved eight subject programs, including the Siemens test suite and space from SIR (Software Infrastructure Repository) [16], along with their faulty versions and test cases. Table 4 provides more information about these subject programs and test cases. Note that, since the test suites for space are relatively large (13525), we opted to randomly select a smaller subset of 738 cases.

| Subject | Versions | LOC | Test cases | Description |
|---|---|---|---|---|
| print_tokens | 7 | 536 | 4140 | Lexical analyzer |
| print_tokens2 | 10 | 387 | 4115 | Lexical analyzer |
| replace | 27 | 554 | 5540 | Pattern replacement |
| schedule | 4 | 425 | 2650 | Priority scheduler |
| schedule2 | 9 | 766 | 2710 | Priority scheduler |
| Tcas | 41 | 173 | 1578 | Altitude separation |
| tot_info | 23 | 494 | 1052 | Information measure |
| Space | 38 | 6445 | 13525 | Array definition language |

### 4.2 Fault versions

We created 159 multiple-fault versions of the subject programs by taking different combinations of the available faults. We used one-fault version programs, where the fault was in a single line of source code, and discarded versions with runtime errors and those with no failed test cases. In each subject, for each occurrence of multiple faults, we generated up to the number of faulty versions using the SIR. Therefore, the exact number of multiple-fault versions for each subject is the same as the sum of the faulty versions shown in Table 4 (a total of 159 multiple-fault versions).

### 4.3 Evaluation metrics

According to the fault localization literature [8][18], fault localization evaluation metrics are defined as the percentage of the program that needs to be examined before reaching the first statement (when ranking metrics are used to order executable statements). As Equation (4) indicates, the range of possible values for the fault localization expense varies, and the effectiveness of the employed fault localization technique decreases as the expense value increases. This value is indicative of the time or effort that a developer spends while finding/using the ranks computed by the fault localization technique. This metric, which we refer to as the “expense”, is computed by the following equation:

Expense = \(\frac{\text{rank of fault}}{\text{size of program}} * 100\) (4)

## 5 Results and Analysis

In our experiments, we apply the weighted technique to all of the metrics mentioned in Section III and to all of the subject programs listed in Section IV. We also investigate its effectiveness in improving the performance of these SFL techniques on several subject programs. We present our experimental results in Figures 2, 3, 4, and 5. In each figure, the vertical axis (horizontal axis in Figure 2) represents the average expense required to examine the source code. All of the experiments were carried out on a Windows 7 machine with a 3.7 GHz Intel quad-core CPU and 8 GB of memory.

### 5.1 Effectiveness of the proposed weighting technique

Table 5 shows that our weighting technique achieves better or similar performance than existing unweighted techniques, with an average improvement of 7 %. These results are illustrated in Figure 2.

![](img/c6b1bfa9df48bd78e0ae00d345623c12_131_0.png)

Figure 2 Total average expense (unweighted vs. weighted)

| Subject | Unweighted | Weighted | Improvement |
|---|---|---|---|
| print_tokens | 2.52 | 2.27 | 9.92 % |
| print_tokens2 | 2.69 | 2.47 | 8.18 % |
| replace | 3.40 | 2.99 | 12.06 % |
| schedule | 2.70 | 2.58 | 4.44 % |
| schedule2 | 2.71 | 2.61 | 3.69 % |
| tcas | 3.33 | 3.07 | 7.81 % |
| tot_info | 2.41 | 2.41 | 0.00 % |
| space | 1.39 | 1.26 | 9.03 % |
| Total | 2.64 | 2.46 | 7.02 % |

### 5.2 Different subject programs

An additional consideration is made by looking into each subject program separately. Figure 3 depicts the average expense for each subject program. Our weighting technique outperforms almost all of the subject programs in terms of the average expense (with the exception of a single program). These improvements range between 3.69 % and 12.06 %. Our technique shows equivalent performance to the tot_info program. We speculate this range in performances comes from the characteristics of the program, which affect the results.

![](img/c6b1bfa9df48bd78e0ae00d345623c12_131_1.png)

Figure 3 Average expense for each subject program

### 5.3 Different ranking metrics

Figure 4 visualizes the average expense for each ranking metric. Our weighting technique outperforms all of the metrics in terms of the average expense: this improvement ranges between 3.69 % and 16.30 %. We also speculate that this range in improvement comes from the characteristic of the various ranking metrics. Table 6 shows the results in greater detail.

| Subject | Unweighted | Weighted | Improvement |
|---|---|---|---|
| Tarantula | 2.44 | 2.35 | 3.69 % |
| Ochiai | 2.31 | 2.22 | 3.90 % |
| Jaccard | 2.34 | 2.24 | 4.27 % |
| AMPLE | 2.88 | 2.78 | 3.47 % |
| Naish2 | 1.84 | 1.54 | 16.30 % |
| GP13 | 1.79 | 1.53 | 14.53 % |

### 5.4 Weighting parameter effect

To determine the best threshold parameterization, which is the same as finding the optimal weighting value of \(\alpha\), another experiment was conducted. Figure 5 shows the average expense for different weighting values. This indicates that if the weight is too high the performance can be degraded (as opposed to reducing the expense). We speculate that the optimal α value varies according to characteristics of the subject program and the ranking metric. A study to obtain the optimum value of α for each program and metric will be conducted in the future. In this experiment, to generate preliminary experimental results, we typically fixed the weighting value at α = 2.25.

![](img/c6b1bfa9df48bd78e0ae00d345623c12_132_0.png)

![](img/c6b1bfa9df48bd78e0ae00d345623c12_132_1.png)

## 6 Threats to Validity

There are a number of potential factors that could threaten the validity of our experiment. Here, we discuss these one by one.

We evaluated only eight small/medium-sized C programs in our experimental evaluation. However, all of these real-world programs are widely used and our technique was evaluated across 159 multiple-fault versions. Hence, we expect the results from our study to be sufficiently representative. Additional experiments with large-scale programs will be conducted in the future.

We verified our experiment with six ranking metrics. We expect other suitable fault localization algorithms to deliver similar results; this will also be studied in our future work.

Finally, as mentioned in Section III, we created multiple-fault versions of programs by randomly selecting a number of available faults. It is possible that these faults could be non-representative of real faults. However, due to a lack of fault data for multiple-fault research, many researchers have manipulated multiple-fault versions of programs by using combination-based fault injection. We made multiple faults by combining existing available faults; this was done because we believe that it is difficult to minimize problems while artificially generating multiple faulty versions in order to simulate realistic faults by the mutant generating process [19].

## 7 Conclusions And Future Work

In this paper, we proposed an enhanced technique of fault localization for multiple-fault environments. This was done by using weighting to improve the effectiveness of SFL by incorporating information extracted from failed test cases caused by multiple faults. Additionally, we experimentally evaluated the performance of our technique and compared it to various types of real programs and metrics with multiple-fault versions. The results show that our proposed weighting technique can locate faults more precisely than existing unweighted methods. Furthermore, we investigated the dependency between the performance of the proposed weighting technique with different subject programs and ranking metrics.

In the future, we plan to conduct more empirical studies by using large-scale programs, ranking metrics, and multiple-fault versions. Additionally, as mentioned in Section V, we will investigate how the optimal α value changes according to the characteristics of the subject programs and metrics.

## 8 Acknowledgments

This research was supported by the Next Generation Information Computing Development Program through the National Research Foundation of Korea (NRF), and is funded by the Ministry of Education, Science and Technology (No. 2015045358) and the MISP (Ministry of Science, ICT & Future Planning), Korea, under the National Program for Excellence in Software is supervised by the IITP (Institute for Information & Communications Technology Promotion).

## 9 References

- [1] Vessey, Iris. "Expertise in debugging computer programs: A process analysis." International Journal of Man-Machine Studies 23.5 (1985)
- [2] Jones, James A., and Mary Jean Harrold. "Empirical evaluation of the tarantula automatic fault-localization
