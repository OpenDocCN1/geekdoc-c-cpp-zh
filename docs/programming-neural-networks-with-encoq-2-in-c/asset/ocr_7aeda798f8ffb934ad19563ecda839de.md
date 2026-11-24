# Figure 6.1: GUI Training

![](bbox=[0.11, 0.13, 0.52, 0.33])

When you are ready to stop training, simply click “Stop” and training will cease. Once training has stopped, the neural network will be saved to the **forest.eg** file. As you can see from the above dialog, I ran the training for over two days. I allowed it to continue even further. However, training progressed very slowly after this point. Training was stopped once I had reached 63,328 iterations. This took five days and eleven hours. The additional three days of training had only lowered the error rate from 7.4% to 7.19%.

Now that the neural network has been trained, it is time to evaluate its performance.

# Evaluating the Network

While evaluating the performance of the neural network the **evaluate.csv** file is used. This file contains the 25% of the raw data that was saved for evaluation. To evaluate the neural network you should run the example with the evaluate argument.

```
ConsoleExamples ForestCover evaluate
```

Of course you will need to add the appropriate path and class path information. Once the program executes, you will see the following output.

```
Total cases:145253
Correct cases:92725
Correct percent:64%
```