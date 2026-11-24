```
Tree Type #0 - Correct/total: 35560/52986 (67%)
Tree Type #1 - Correct/total: 39151/70779 (55%)
Tree Type #2 - Correct/total: 6724/8947 (75%)
Tree Type #3 - Correct/total: 650/681 (95%)
Tree Type #4 - Correct/total: 2227/2384 (93%)
Tree Type #5 - Correct/total: 3451/4348 (79%)
Tree Type #6 - Correct/total: 4962/5128 (97%)
```

The above output is from a neural network that was trained to a 7.19% error rate. Overall, the success rate was 62%. However, you will notice that tree type #1 is the primary reason for this somewhat low score. Most of the other tree types scored at least 70% or higher. Some scored 90% or higher.

Further training may be able to improve it. More advanced handling of the data may improve it as well. This example does not make use of the “wilderness area” column. This column tells from which wilderness area the data was collected. You may want to limit the example to only one wilderness area, or in some way incorporate this field into the input data for the neural network. The four areas are relatively close, so it is unlikely that it will have a significant effect; however, it is an area for further study.

Another method to further refine the results might be to examine what tree type the network is consistently guessing incorrectly for tree type 0. It could be that these two species of trees are very similar and some additional criteria might be required to tell them apart.

In the past few sections you saw how to execute the forest cover example. In the next section we will examine how the forest example was constructed.

# Understanding the Forest Cover Example

The last few sections described how to execute the forest cover example. We will now look the source code behind the forest cover neural network example. There are several files that make up this example. These files are listed here.

+   - Constant.cs – Configuration information for the program.
+   - Evaluate.cs – Evaluate the trained neural network.
+   - ForestCover.cs – Main entry point for the program.
+   - GenerateData.cs – Generate the data files.
+   - TrainNetwork.cs – Train the neural network.