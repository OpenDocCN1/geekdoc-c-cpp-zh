
executed test case, a fault exists among the statements that were visited in the test during execution. However, we cannot expect to determine the exact fault location by using only the failed test case. Therefore, the passed test cases are also used to narrow down the fault location.

Table 1 describes some of the notations that are commonly used in the fault localization field. fi contains binary information indicating whether the statement was visited or not.

| Notation | fi | ei | Statement hit | Test result |
|---|---|---|---|---|
| a11 | 1 | 1 | O | Fail |
| a10 | 1 | 0 | O | Pass |
| a01 | 0 | 1 | X | Fail |
| a00 | 0 | 0 | X | Pass |

ei contains binary information that describes the test result (pass or fail). If the test case (Ti), which is one of the test cases in the test pool, was executed during the runtime and the test result was fail, a certain statement (s) can be described as either a11 (this line was visited) or a01 (this line was not visited). In the same way, if the test result was pass, a certain statement (si) can be described as either a10 (this line was visited) or a00 (this line was not visited). Therefore, according to the test result, every statement will be counted with one of four types of notation (a11, a10, a01, or a00). Table 2 gives an example with five test cases, of these, the first four fail.

| | T1 | T2 | T3 | T4 | T5 | a00 | a01 | a10 | a11 |
|---|---|---|---|---|---|---|---|---|---|
| Stmt1 | 1 | 1 | 1 | 0 | 1 | 1 | 1 | 0 | 3 |
| Stmt2 | 1 | 1 | 0 | 0 | 0 | 0 | 2 | 1 | 2 |
| Stmt3 | 1 | 0 | 1 | 1 | 1 | 1 | 1 | 0 | 3 |
| Stmt4 | 0 | 1 | 0 | 1 | 1 | 1 | 2 | 0 | 2 |
| Result | 1 | 1 | 1 | 1 | 0 | | | | |

A variety of ranking metrics have been proposed and studied, including Tarantula [2], Ochiai [3], Jaccard [21], AMPLE [20], Naish2 [22], GP13 [17], and Hybrid [11]. Each of these calculates suspicious fault ratios in a different way. We describe two representative ranking metrics below.

```
Tarantula = \frac{\frac{a11}{a11 + a01}}{\frac{a11}{a11 + a01} + \frac{a10}{a10 + a00}} (1)
```

J. A. Jones et al. developed Tarantula [2], which aims to show the suspiciousness of every statement. In addition, they conducted an experimental program based on the language C.

```
Naish2 = a11 - \frac{a10}{a10 + a00 + 1} (2)
```

L. Naish et al. proposed an optimal risk evaluation formula [22] with respect to their model and performance measurement. To simulate a single-fault program, a model program and the average performance over all possible multisets of the execution paths was used for performance measure.

## 2.2 Effectiveness of SFL in the context of multiple faults

Many approaches have been proposed in an attempt to elucidate fault interactions and their repercussions. J. A. Jones et al. [2] reported that the effectiveness of the techniques declines for all faults as the number of faults increases. Debroy and Wong [4] explored the idea of fault interference by examining the Siemens test suite. N. DiGiuseppe et al. extended their research by classifying fault interactions into one of four types: independent, synergy, obfuscation, and multiple [6]. They also verified the total cost to resolve all faults as the number of faults increases [5].

## 2.3 Classifying failing test cases

In [8], J. A. Jones and colleagues investigated the use of failure clustering to remove “noise” caused by one fault inhibiting the localization of another. W. Hogere et al. explored various alternative clustering algorithms to increase parallelism by using algorithms from integer linear programming [10]. However, as they mentioned, relying on the fact that each cluster focuses on a single fault does not seem realistic.

Yu et al. [9] proposed a technique that can be used to distinguish failing test cases that executed a single fault from those that executed multiple faults. To achieve the goal, their technique uses extracted information from a set of fault localization ranked lists, each of which is produced for a certain failing test and the distance between a failing test and the passing test that most resembles it. They mainly aimed to separate failing test cases that executed a single fault in order to apply an existing approach (SFL, automated fault repairing, failure clustering, etc.). Alternatively, our approach focuses on failed test cases executing multiple faults.

## 2.4 Weighting test cases in SFL

Naish et al. [12] proposed a weighting strategy for failed tests. Failed tests that cover few statements provide more information than other types of failed tests. Thus, they assumed that the weight of a failed test is inversely proportional to the number of statements exercised in the test. In [13], they also proposed an approach where the frequency execution count of each program statement, executed by a respective test, is used.

Bandyopadhyay et al. [14] extended the idea of the nearest neighbor model [18] to utilize the relative importance of different stating test cases for calculation of suspiciousness scores. They stated that the importance of a passing test case is proportional to its average proximity to the failing test cases.

Y. Li et al. [15] proposed a weight-based refinement for SFL techniques depending on the execution information and the test status. They treated test cases as being unequally important and improved the effectiveness by exploiting varying weights according to the distribution of the test cases.

However, all of these weighting techniques assume a single-fault situation; we expect that their performance will be degenerated in a multiple-fault environment.

![](img/c6b1bfa9df48bd78e0ae00d345623c12_129_0.png)

Figure 1 Overall procedure of proposed approach

## 3 Proposed Approach

In this chapter, we explain the detailed mechanism of our suggested weighting approach. Our approach is based on the assumption that if we identify failed test cases executing multiple faults, each statement of these test cases will be more suspicious than those executing a single fault stochastically. Hence, we assign more weight to statements visited by multiple test cases.

### 3.1 Overall procedure

In Figure 1, we describe the overall procedure of our proposed approach; this is similar with the general SFL technique. First, the test suite and target subject program are inserted as the input data. Next, the spectrum data are extracted by executing test suites on the subject program. Then, two additional steps are executed. When classifying the test case, failed test cases are classified into one of two groups: single-fault-executing test cases and multiple-fault executing-test cases. After classifying the test cases, we grant more weight to multiple-fault-executing test cases. Finally, a ranked list of each statement, in descending order by the suspicious score, is calculated according to each ranking metric.

Any ranking metric can be used with our approach. In this paper, we use Tarantula, Ochiai, Jaccard, AMPLE, Naish2, and GP13, which are popular in the literature.

### 3.2 Classifying test cases

Basically, we extend Yu’s technique [9] to classify failed test cases as either single-fault-executing test cases or multiple-fault-executing cases. This is done by using the pattern of the spectrum to classify the test cases. We modified their technique by using the hamming distance to calculate the distance between the binary coverage information of the test cases. We checked the accuracy of our results to determine whether this can be used to classify failed test cases; our results were found to be similar to theirs, which indicates that the performance is sufficiently high.

### 3.3 Weighting test cases

After the multiple-fault-executing test cases were classified, proper weights were granted to each statement that was visited by the test. We used relative weights; for instance, we assigned a weight αt = 1 to all values in the case of single-fault test cases, as is done in the general SFL technique. Alternatively, we assigned a weight αt = α (>1) to all values in the case of multiple-fault test cases. The α value is introduced as a parameter to represent the different weights to multiple test cases. We check the performance of each metric according to variations of the α value.

To calculate α11 for each statement, we take the sum of the weights of the failed test cases.

```
α^{11} = \sum_{s,t=1}^{N} αt \frac{N}{W} (3)
```

αt : the relative weight of each failed test case

N : the number of failed test cases

W : the sum of the relative weights αt

As an example, with data from Table 2, the relative weights for test cases 1-4 are 1.6, 0.8, 0.8 and 0.8 if we assume that T1 is a multiple-fault-executing test case and α=2 (N=4
