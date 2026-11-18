# 4.3 Measurements

The accuracy is important measurement criterion to analyze the results of the experiments. Therefore, we choose calculating ratio by true positive sample size (TP) and total sample size. The total sample size is sum of the TP, true negative sample size (TN), false positive sample size (FP) and false negative sample size (FN). Our measurement indices are more precise than [36]. The criterion measurements of detection rate and accuracy are the standard evaluation forms by [37]. The detailed descriptions are shown in formulation (9) to (11) as follows:

```
Detection rate(%) = \frac{TP}{Total\_sample\_size} \times 100\% (9)
Accuracy(%) = \frac{TP}{Total\_sample\_size} \times 100\% (10)
Duration time(s) = T_r + T_i + T_o (11)
```

T_r is content parsing time, T_i is number of loop iteration time, T_o is output outcome time

# 4.4 Statistical and Numerical Analysis

The experiments analyze system performance involving its efficiency and effectiveness to attack detection and attack identification under DDoS. DDIMA S is compared with random methods and traditional swarm algorithm [23]. Simultaneously, we run the trials of experiment through log data of network topology for obtaining the results in parameter design. Meanwhile, the proposed BFS algorithm is to improve search neighborhood solutions. The detailed experimental results of BFS are shown in later paragraph. The measurement indices in experimental datagram comprise the detection rate, the accuracy and the duration time. Then, different experimental factors would affect these results of measurement indices.

From Table 1 to Table 6 show aggregate average detection rate (AADR) is 95.08% from particular example, average accuracy (AA) reaches 83.92% and 8.12 seconds of average duration time (ADT) under different number of iterations and number of ants. In (80, 80) and (100, 100) levels, the accuracy is decreasing in Table 1, Table 3, Table 4 and Table 6 respectively. The rational reason should be explained for the system framework hold searching other probable solutions such that might find local solutions and update it after finding the best-so-far solutions. Therefore, quality of the solutions would be affected to cause accuracy that may fall in or fall out acceptance, furthermore, accuracy are still remaining about 70%. Duration times of computation are convergence that all levels is within half a minute. The experimental examples show that proposed algorithm framework could be convergence rapidly. In the complicated network traffic and topology environment, it exhibits sensitive detection ability when attackers are launching. By way of experimental results of Table 2 and Table 6, average detection rate (ADR) is shown 87.25% and 85.25%. Identically, AA is 82% and 85% respectively. In different levels, deviation of detection rate and accuracy are acceptable, therefore system holds stable features. To follow ADR is more than 99.2% in Table1, Table3, Table4 and Table5. Alternatively, Table2 and Table6 are