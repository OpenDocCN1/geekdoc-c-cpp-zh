```
this.iteration++;
if (this.iteration > 100)
this.updateTimer.Enabled = false;
```

Next we choose a random color to train on.

```
int idx = (int)(ThreadSafeRandom.NextDouble() * samples.Count);
INeuralData c = samples[idx];
```

This pattern is trained on.

```
this.train.TrainPattern(c);
```

We now decay the learning rate and radius according to parameters that were specified in the constructor.

```
this.train.AutoDecay();
DrawMap();
```

This process continues for 100 iterations. By the final iteration, the colors will be grouped.

# Summary

Up to this point in the book all of the neural networks have been trained using a supervised training algorithm. This chapter introduced unsupervised training. Unsupervised training provides no feedback to the neural network like the error rates we previously saw.

A very common neural network type that can be used with unsupervised training is the Self Organizing Map (SOM), or Kohonen neural network. This neural network type has only an input and output layer. This is a competitive neural network: the neuron that has the highest output is considered the winning neuron.

A SOM trains by taking an input pattern and seeing which output neuron has the closest weight values to this input pattern. The closest matching neuron, called the Best Matching Unit (BMU) is then trained. All neighboring neurons are also trained. The degree to which neighbors are trained, and which neurons are even neighbors, is determined by a neighborhood function. The most commonly used neighborhood functions are variants of the Gaussian function.