As you can see, we use a training set-based scoring object. For more information about simulated annealing, refer to Chapter 8, “Other Supervised Training Methods”. The primary training technique is backpropagation propagation.

```
ITrain trainMain =
 new Backpropagation(network, trainingSet, 0.00001, 0.0);
```

We will use a **StopTrainingStrategy** to tell us when to stop training. The **StopTrainingStrategy** will stop the training when the error rate stagnates. By default stagnation is defined as less than a 0.00001% improvement over 100 iterations.

```
StopTrainingStrategy stop = new StopTrainingStrategy();
```

These strategies are added to the main training technique.

```
trainMain.AddStrategy(new Greedy());
trainMain.AddStrategy(new HybridStrategy(trainAlt));
trainMain.AddStrategy(stop);
```

We also make use of a greedy strategy. This strategy will only allow iterations to improve the error rate of the neural network.

```
int epoch = 0;

while (!stop.ShouldStop())
{
 trainMain.Iteration();
 app.WriteLine("Training " + what + ", Epoch #"
 + epoch + " Error:" + trainMain.Error);
 epoch++;
}
return trainMain.Error;
```

The loop continues until the stop strategy informs us that we should stop.

# The Jordan Neural Network

Encog also contains a pattern for a Jordan neural network. The Jordan neural network is very similar to the Elman neural network. Figure 12.4 shows a Jordan neural network.