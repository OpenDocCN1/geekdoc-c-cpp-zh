```
pattern.ActivationFunction = new ActivationTANH();
pattern.InputNeurons = 1;
pattern.AddHiddenLayer(2);
pattern.OutputNeurons = 1;
return pattern.Generate();
}
```

As you can see from the above code, the **ElmanPattern** is used to actually create the Elman neural network. To see the actual code used to produce an Elman neural network, without using a pattern, refer to Appendix C.

# Training an Elman Neural Network

Elman neural networks tend to be particularly susceptible to local minima. A local minimum is a point where training stagnates. Visualize the weight matrix and thresholds as a landscape with mountains and valleys. To get to the lowest error, you want to find the lowest valley. Sometimes training finds a low valley and searches near this valley for a lower spot. It may fail to find an even lower valley several miles away.

This example's training uses several training strategies to help avoid this situation. The training code for this example is shown here. The same training routine is used for both the feedforward and Elman networks. The same RPROP training technique we used for feedforward networks is used. RPROP is not as efficient as it is for feedforward networks. However, adding a few training strategies helps greatly. The **TrainNetwork** method is used to train the neural network. This method is shown here.

```
private double TrainNetwork(String what, BasicNetwork network,
INeuralDataSet trainingSet)
{
```

One of the strategies employed by this program is a **HybridStrategy**. This allows an alternative training technique to be used if the main training technique stagnates. We will use simulated annealing as the alternative training strategy.

```
ICalculateScore = new TrainingSetScore(trainingSet);
ITrain trainAlt = new NeuralSimulatedAnnealing(
                    network, score, 10, 2, 100);
```