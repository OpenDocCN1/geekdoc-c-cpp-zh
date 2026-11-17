![](bbox=[0.13, 0.11, 0.8, 0.45])

Fig. 1.4. Optimal complexity of models evaluated with CR–criterion of regularity taken from [9].

the forecasting abilities of identified model are very dependent on
the dividing ratio.

The main procedure for GMDH algorithm implementation is
described in steps.

Step 1: The first step is the separation of the data into training and
checking sets. The training data are used for the estimation of the
weights of GMDH neurons while the checking data are used for orga-
nizing the network architectures. The division of data is conducted
heuristically either by selecting random points for each set or based
on the data variance. For example, the points with high variance are
used in the checking set to ensure that the selected model is gener-
ized and can extrapolate outside the data in the training set [10].

Step 2: The second step involves the generation of all possible com-
binations of two inputs among all the input variables. The number
of combinations is given by n = m(m-1)/2 where m and n are the