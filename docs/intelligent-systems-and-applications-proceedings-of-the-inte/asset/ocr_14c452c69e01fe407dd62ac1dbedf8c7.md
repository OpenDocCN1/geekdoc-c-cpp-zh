The similarity is derived from Euclidean distance between cluster head and captured malware. BinaryPattern_j means the vector extracted from captured malware using Nataraj's approach, and BinaryPattern_c is vector of binary feature from cluster head. The value of BinaryPatternSim(fc) will be between 1 and 0. The larger the value the more similar between cluster head and captured malware.

# Scenario 3: Both captured malware and cluster head contain several source code and binary files: To get the similarity between cluster head and captured malware in this scenario, we have to count the overall similarity from feature of source code, feature of file name, feature of file structure and feature of binary file. Equation 4 illustrates overall similarity of feature from source code in Scenario 3

```
CodeSim(f,c) = \frac{\sum_{i=1}^{n} \sum_{j=1}^{m} Max(CodePatternSim(f,c,i))}{Max(n,m)} ......(4)
```

Given there are n source files in captured malware (f_1, f_2, f_3...f_n) and m source files in cluster head (c_1, c_2, c_3...c_m), for each source code file f_i will count similarity value with every source (c_1, c_2, c_3...c_m) of cluster head, the maximum value will be selected as similarity of f_i and c_j. The value of CodeSim(f,c) will be between 1 and 0. The larger the value the more similar between cluster head and captured malware.

Equation 5 illustrates similarity of feature of binary file in Scenario 3

```
BinarySim(f,c) = \frac{\sum_{i=1}^{n} \sum_{j=1}^{m} Max(BinaryPatternSim(f,c,i))}{Max(n,m)} ......(5)
```

The value of BinarySim(f,c) is also between 0 and 1. The larger the value the more similar cluster head and captured malware.

Equation 6 illustrates similarity of feature of file name in Scenario 3

```
FNameSim(f,c) = \alpha(1 - \frac{EditDist(FNPattern_{first}, FNPattern_{first})}{Max(FNLen_{first}, FNLen_{first})}) + (1-\alpha)(\frac{EditDist(FNPattern_{second}, FNPattern_{second})}{Max(FNLen_{second}, FNLen_{second})}) ......(6)
```

Equation 6 is based on equation 2, FNPattern_{first} is a string which is the file and directory name in root directory of captured malware. FNPattern_{second} is the file name feature in second level directory of captured malware. FNLen_{first} is the length of FNPattern_{first}, and FNLen_{second} is the length of FNPattern_{second}. In this paper we just use root directory and second level directories to measure the similarity duo to performance consideration. The value of FNameSim(f,c) will be between 1 and 0. The larger the value the more similar between cluster head and captured malware.

Equation 7 illustrates similarity of feature of file structure in Scenario 3.

```
StrucSim(f,c) = \beta(\frac{diff(FSPattern_{first}, FSPattern_{first})}{Max(FSNum_{first}, FSNum_{first})}) + (1-\beta)(\frac{diff(FSPattern_{second}, FSPattern_{second})}{Max(FSNum_{second}, FSNum_{second})}) ......(7)
```