
We obtain the three weight values from the matrix and use the ConvertColor method to convert these to RGB components.

```csharp
int red = ConvertColor(
    this.synapse.WeightMatrix[0, index]);
int green = ConvertColor(
    this.synapse.WeightMatrix[1, index]);
int blue = ConvertColor(
    this.synapse.WeightMatrix[2, index]);
```

These three components are used to create a new Brush object.

```csharp
Color c = Color.FromArgb(red, green, blue);
Brush brush = new SolidBrush(c);
```

A filled rectangle is displayed to display the neuron.

```csharp
g.FillRectangle(brush, x * CELL_SIZE,
    y * CELL_SIZE, CELL_SIZE, CELL_SIZE);
}
}
```

Once the loops complete, the entire weight matrix has been displayed to the screen.

## Training the Color Matching SOM

The CompetitiveTraining class must be setup so that the neural network will train. However, we first need a neighborhood function. For this example, we are going to use the NeighborhoodGaussianMulti neighborhood function. This neighborhood function is capable of supporting a multi-dimensional Gaussian neighborhood function. The following line of code creates this neighborhood function.

```csharp
this.gaussian = new NeighborhoodGaussianMulti(
    SOMColors.WIDTH, SOMColors.HEIGHT);
```

The constructor being used here creates a two-dimensional Gaussian neighborhood function. The first two parameters specify the height and width of the grid.

There are other constructors that can create higher dimensional Gaussian functions. Additionally, there are other neighbor functions provided by Encog. The two most common are the **NeighborhoodGaussian** and **NeighborhoodGaussianMulti**, which respectively implements a one-dimensional and a multi-dimensional Gaussian neighborhood function. The complete list of neighborhood functions is listed here.

- NeighborhoodBubble
- NeighborhoodGaussian
- NeighborhoodGaussianMulti
- NeighborhoodSingle

The **NeighborhoodBubble** only provides one-dimensional neighborhood functions. A radius is specified, and anything falling within that radius will get the full effect of training. The **NeighborhoodSingle** functions as a single-dimensional neighborhood function and will allow only the BMU to receive the effects of training.

We must also create a **CompetitiveTraining** object to make use of the neighborhood function.

```csharp
this.train = new CompetitiveTraining(
 this.network, 0.01, null, gaussian);
```

The first parameter specifies the network to train. The second parameter is the learning rate. We will automatically decrease the learning rate, so the learning rate specified here is not important. The third parameter is the training set. We will randomly feed colors to the neural network, so the training set it's not needed. Finally, the fourth parameter is the neighborhood function that was just created.

A timer provides the SOM training for this example. This allows the training to progress while the user watches. The background thread is implemented here.

```csharp
private void updateTimer_Tick(object sender, EventArgs e)
{
```

This method begins by creating the 15 random colors for which the neural network will be trained. This training will continue for 100 iterations.

```csharp
this.iteration++;
if (this.iteration > 100)
this.updateTimer.Enabled = false;
```

Next we choose a random color to train on.

```csharp
int idx = (int)(ThreadSafeRandom.NextDouble() * samples.Count);
INeuralData c = samples[idx];
```

This pattern is trained on.

```csharp
this.train.TrainPattern(c);
```

We now decay the learning rate and radius according to parameters that were specified in the constructor.

```csharp
this.train.AutoDecay();
DrawMap();
```

This process continues for 100 iterations. By the final iteration, the colors will be grouped.

## Summary

Up to this point in the book all of the neural networks have been trained using a supervised training algorithm. This chapter introduced unsupervised training. Unsupervised training provides no feedback to the neural network like the error rates we previously saw.

A very common neural network type that can be used with unsupervised training is the Self Organizing Map (SOM), or Kohonen neural network. This neural network type has only an input and output layer. This is a competitive neural network: the neuron that has the highest output is considered the winning neuron.

A SOM trains by taking an input pattern and seeing which output neuron has the closest weight values to this input pattern. The closest matching neuron, called the Best Matching Unit (BMU) is then trained. All neighboring neurons are also trained. The degree to which neighbors are trained, and which neurons are even neighbors, is determined by a neighborhood function. The most commonly used neighborhood functions are variants of the Gaussian function.

Neural networks are very adept at recognizing patterns. Most of the examples illustrated in the book so far have focused on pattern recognition. Neural networks can also recognize patterns in time. This allows the neural network make predictions. The next chapter will focus on predictive neural networks.

## Questions for Review

1. What is another common name for the Self Organizing Map (SOM)?
2. What is the purpose of a neighborhood function to the training of a Self Organizing Map?
3. Calculate the Euclidean distance between [1, 2, 3] and [-3, -2, -1].
4. How is the “error rate” calculated for a Self Organizing Map (SOM)?
5. What will most neighborhood functions return for the Best Matching Unit (BMU)?
6. If the learning rate were 0.5 and the neighborhood function returned 0.25, what percent of the training would be applied to this neuron?
7. Do SOM neural networks have threshold values?
8. Which activation function is used with a SOM?
9. The Gaussian function allows you to specify a width, center and peak. What center and peak values are typically used for a SOM neighborhood function?
10. Which neighborhood function has no radius and only allows the BMU to learn?

## Terms

- Best Matching Unit (BMU)
- Competitive Training
- Gaussian Neighborhood Function
- Kohonen Neural Network
- Neighborhood Function
- Self Organizing Map (SOM)

## Chapter 10: Using Temporal Data

- How a Predictive Neural Network Works
- Using the Encog Temporal Dataset
- Attempting to Predict Sunspots
- Using the Encog Market Dataset
- Attempting to Predict the Stock Market

Prediction is another common use for neural networks. A predictive neural network will attempt to predict future values based on present and past values. Such neural networks are called temporal neural networks, because they operate over time. This chapter will introduce temporal neural networks and the support classes that Encog provides for them.

In this chapter, you will see two applications of Encog temporal neural networks. First, we will look at how to use Encog to predict sunspots. Sunspots are reasonably predictable, and the neural network should be able to learn future patterns by analyzing past data. Next, we will examine a simple case of applying a neural network to making stock market predictions.

Before we look at either example we must see how a temporal neural network actually works. Simple, recurrent neural networks will be discussed later in this book. A temporal neural network is usually either a feedforward or simple recurrent network. Structured properly, the feedforward neural networks we have seen so far could be structured as a temporal neural network. It is the meaning that we assign to the input and output neurons that make a network a temporal neural network.

## How a Predictive Neural Network Works

A predictive neural network uses its inputs to accept information about current data and uses its outputs to predict future data. It uses two “windows,” a future window and a past window. Both windows must have a window size, which is the amount of data that is either predicted or is needed to predict. To see the two windows in action, consider the following data.

```
Day 1: 100
Day 2: 102
Day 3: 104
Day 4: 110
Day 5: 99
```
