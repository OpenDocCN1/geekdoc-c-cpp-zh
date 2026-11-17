+   3. Length of analogues k.

+   4. Weight coefficients \(\lambda_i\) values for analogues complexing.

# Step 3.1: Search of optimal variables set.

Generally, there are two methods used for determining the optimal variables; these are inductive learning and correlation methods. In the inductive learning approach, at first, the one-dimensional sorting of input variables sets X is conducted while parameters F, k, and \(\lambda_i\) are fixed. This is a strong (but not obligatory) optimization step of the algorithm. The optimal set of variables X is found by one of the inductive parametric algorithms. It is recommended [2] that if there are many attributes (n is large) and the number of measurements is small (M \(\le\) 2n), then it is better to use the “Wroslaw taxonomy” (also called correlation algorithm). Initially, a table of paired attributes (G) is set up. Using this matrix, the graphs of interrelated attributes for different limit values of the correlation coefficient are set up. One attribute that is correlated least with the output quantity is chosen for each graph. Ultimately, an ensemble of attributes which is correlated as little as possible with the output is determined.

Both of these methods for searching optimal variables are computationally expensive when the number of variables is very large. To solve this problem, we introduce the use of principal component analysis (PCA) to reduce the dimension of the problem while retaining the characteristics of the original large number of variables.

# Step 3.2: Number and length of patterns.

Two-dimensional sorting for the number of analogues F and their length k is an important step of the parameter optimization. If it is necessary to reduce computations, it can be simplified to one-dimensional sorting for F using the fixed length k. The matrices of Euclid distances between analogues should be recalculated before sorting for each value of k.

The preliminary clustering of patterns and search for analogues among only the nearest clusters to pattern \(A_0\) improves the results of forecasting. The GMDH objective computer clustering (OCC) algorithm is used to divide patterns into clusters according to minimal Euclidean distance. The output pattern \(A_0\) is associated with the nearest cluster and the search for analogues \(A_i\) is provided in this cluster only. Such an additional step helps us to understand typical behaviors of the object and make the interpretation of results much easier.