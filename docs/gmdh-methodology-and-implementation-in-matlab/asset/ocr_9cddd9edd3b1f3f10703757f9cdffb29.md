```
% plot graphs of observed and estimated
Plot_Observed.EstimatedValues;
% End of program
```

# 2.3. Case Studies

# 2.3.1. Case Study 1

This problem is taken from Farlow's book: "A SAS Program for Simplified GMDH Models": Michael H. Prager, pp. 291-315. There are 26 data points consisting of five input variables (not described) and one output variable as shown in Table 2.1.

# Input:

+   - Number of independent variables = 5
+   - Number of data points = 26
+   - Number of levels GMDH performs before stopping = 1
+   - Fractional increase in the number of variables at each iteration = 0.2

# Output:

Since there are five inputs, \(\binom{m}{2} = m(m-1)/2 = 5(5-1)/2 = 10\) pairs of two variables taken at a time. Consequently, there are 10 objective functions (external criterion values) arranged in a non-decreasing order in the array \(d\). It is important to understand how to interpret the outputs of the GMDH algorithm, listed as GMDH _output information_. In this example, we have used 70% of the total data set for training.

Starting from the first iteration (level), there are five input parameters, so we have p = 10 pairs of inputs obtained from the relation \(p = m(m-1)/2\) where \(m = 5\). We can list these pairs as follows: \((x_{i,1}, x_{i,2})\), \((x_{i,1}, x_{i,3})\), \((x_{i,1}, x_{i,4})\), \((x_{i,1}, x_{i,5})\), \((x_{i,2}, x_{i,3})\), \((x_{i,2}, x_{i,4})\), \((x_{i,2}, x_{i,5})\), \((x_{i,3}, x_{i,4})\), \((x_{i,3}, x_{i,5})\), and \((x_{i,4}, x_{i,5})\), where \(i \in [n_u + 1, n]\) representing the checking data set. The minimum value of the checking error is given by, \(EPI = 0.006\), while the next value is 0.007. These values correspond to neurons 2 and 8 respectively in the first layer of the GMDH network. This shows that neuron 2 is the best