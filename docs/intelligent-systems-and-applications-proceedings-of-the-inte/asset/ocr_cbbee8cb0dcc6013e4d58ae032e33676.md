{ if a >= 0, over-allocation
if a < 0, under-allocation
where n_vm^(allo) is the allocated number of VMs.
lambda_usage is the actual usage of computing resources.

According to this formula, the allocation status is either over-allocation or under-allocation. We assume that the scale of a zone is adjusted according to supporting number of VMs in an MMOG cloud. Therefore, α will be between 0 and 100 if current allocated computing capability is sufficient to support this game zone, and the wasted computing resource is minimized. It is impossible to decrease the over-allocation rate by shutting down supporting VMs in this situation.

# 4.3 Experimental Results

Fig. 6, Fig. 7 and Fig. 8 are the experimental results of our experiments. The results of NN-Load are derived by using a neural network tool provided by MATLAB 7.11.0 (R2010b) to predict server load. The type of the neural network we choose is dynamic time series, which takes d past actual values and d past predicted results as inputs to predict the value in next timestlot. In the NN-Load experiment, since the length of a time slot is 5 minutes, we set d = 24, which means the inputs are the past actual CPU usages and the predicted CPU usages of past two hours, and the output is the predicted CPU usage in the next 5 minutes. The NN-Player+DRP experiment uses the same setting of the NN-Load experiment; its difference from the NN-Load experiment is that the inputs are 24 past actual values and 24 past predicted values of player number, and the output is the predicted player number in the next 5 minutes. The predicted number is a parameter for a load monitor to compute an estimated load.

![](bbox=[0.23, 0.55, 0.77, 0.74])

Fig. 6. Over-allocation rate comparison for three different approaches.

Fig. 6 is the over-allocation rate comparison for the three different approaches. This figure shows that NN-Load approach is more resource efficient, but the following two figures will show the shortcomings of NN-Load approach. Fig. 7 shows that our proposed scheme decreases the probability of under-allocation, and Fig. 8 shows the average over-allocation rate. The results of NN-Load shows that the neural network achieve good accuracy in predicting load. However, it has higher probability to under-allocate