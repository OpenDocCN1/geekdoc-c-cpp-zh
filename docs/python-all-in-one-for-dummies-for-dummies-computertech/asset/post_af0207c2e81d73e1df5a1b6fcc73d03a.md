
## Chapter 2

## Building a Neural Network in Python

Neural networks and various other models of how the brain operates have been around as long as people have been talking about AI. Marvin Minsky, introduced in our last chapter, started mainstream interest in modeling neurons with his seminal work in perceptrons in 1969. At the time, there was widespread “irrational exuberance” about how the perceptron was going to make AI practical very quickly. This attracted a good deal of venture capital to the area, but when many of these ventures failed, investment in neural networks dried up. It is like the concept of fashion in science. What’s popular, sells.

Fast forward 30 years. There is now renewed interest in neural networks. Better models have been built, but the really important thing is that we now have real, useful, and economical applications based on neural networks. Will this lead to another bubble? Most assuredly, but this time the interest should continue because of the application areas that have been developed.

This chapter introduces you to the concept of neural networks and how to implement them in Python.

### Understanding Neural Networks

These are the six attributes of a neural network:

- The input layer of neurons
- An arbitrary amount of hidden layers of neurons
- An output layer of neurons connecting to the world
- A set of weights and biases between each neuron level
- A choice of activation function for each hidden layer of neurons
- A loss function that will provide "overtraining" of the network

Figure 2-1 shows the architecture of a two-layer neural network. Note the three layers in this "two-layer" neural network: The input layer is typically excluded when you count a neural network's layers. By looking at this diagram, you can see that the neurons on each layer are connected to all the neurons of the next layer. Weights are given for each of the inter-neural connecting lines.

A neuron, as the word is used in AI, is a software model of a nervous system cell that behaves more or less like an actual brain neuron. The model uses numbers to make one neuron or another be more important to the results. These numbers are called weights.

![](img/dcee1ad8be3cf272156328b546ca6285_383_0.png)

FIGURE 2-1: A two-layer neural network.

### Layers of neurons

Figure 2-1 shows the input layer, the hidden layer (so called because it is not directly connected to the outside world), and the output layer. This is a very simple network; real networks can be much more complex with multiple more layers. In fact, deep learning gets its name from the fact that you have multiple hidden layers, in a sense increasing the “depth” of the neural network.

Note that you have the layers filter and process information from left to right in a progressive fashion. This is called a feed-forward input because the data feeds in only one direction.

So, now that we have a network, how does it learn? The neuron network receives an example and guesses at the answer (by using whatever default weights and biases that they start with). If the answer is wrong, it backtracks and modifies the weights and biases in the neurons and tries to fix the error by changing some values. This is called backpropagation and simulates what people do when performing a task using an iterative approach for trial and error.

![](img/dcee1ad8be3cf272156328b546ca6285_384_0.png)

FIGURE 2-2: Feed-forward and backpropagation.

After you do this process many times, eventually the neural network begins to get better (learns) and provides better answers. Each one of these iterations is called an epoch. This name fits pretty well because sometimes it can take days or weeks to provide training to learn complex tasks.

An important point to make at this time is that although it may take days or weeks to train a neural net, after it is trained, we can duplicate it with little effort by copying the topology, weights, and biases of the trained network. When you have a trained neural net, you can use it easily again and again, until you need something different. Then, it is back to training.

Neural networks, as such, do model some types of human learning. However, humans have significantly more complex ways available for hierarchically categorizing objects (such as categorizing horses and pigs as animals) with little effort. Neural networks (and the whole deep learning field) are not very good at transferring knowledge and results from one type of situation to another without retraining.

### Weights and biases

Looking at the network in Figure 2-1, you can see that the output of this neural networks is only dependent on the weights of the interconnection and also something we call the biases of the neurons themselves. Although the weights affect the steepness of the activation function curve (more on that later), the bias will shift the entire curve to the right or left. The choices of the weights and biases determines the strength of predictions of the individual neurons. Training the neural network involves using the input data to fine-tune the weights and biases.

![](img/dcee1ad8be3cf272156328b546ca6285_385_0.png)

### BACKPROPAGATION

In the human brain, learning happens because of the addition of new connections (synapses) and the modification of those connections based on external stimuli.

The methods used to propagate from results to previous layers (also called feedback) have changed over the years in AI research, and some experts say that what is behind the latest surge of AI applications and the exit from the last 'AI Winter' (see Book 4, Chapter 1) is the change of algorithms and techniques used for backpropagation.

Backpropagation is a pretty mathematically complex topic. For a more detailed description of the math and how it is used, check out Machine Learning For Dummies, by John Paul Mueller and Luca Massaron (Wiley).

### The activation function

An activation function is an important topic to discuss in building our first neural network. This is a key part of our neuron model. This is the software function that determines whether information passes through or is stopped by the individual neuron. However, you don’t just use it as a gate (open or shut), you use it as a function that transforms the input signal to the neuron in some useful way.

There are many types of activation functions available. For our simple neural network, we will use one of the most popular ones — the sigmoid function. A sigmoid function has a characteristic “S” curve, as shown in Figure 2-3.

![](img/dcee1ad8be3cf272156328b546ca6285_386_0.png)

FIGURE 2-3: An example of a sigmoid function.

Remember we talked about neuron bias earlier in this chapter? If you apply a 1.0 value bias to the curve in Figure 2-3, then the whole curve shifts to the right, making the (0,0.5) point move to (1,0.5).

### Loss function

The loss function is the last piece of the puzzle that needs to be explained. The loss function compares the result of our neural network to the desired results. Another way of thinking of this is that the loss function tells us how good our current results are.

This is the information that we are looking for to supply it to our backpropagation channel that will improve our neural network.

I am going to use a function that finds the derivative of the loss function towards our result (the slope of the curve is the first derivative calculus fans) to figure out what to do with our neuron weights. This is a major part of the “learning” activity of the network.

I have now talked about all the parts of our neural network, so let's go build an example.

### Building a Simple Neural Network in Python

For you to build a neural network, you need to decide what you want it to learn. Here we'll choose a pretty simple goal: implement a three-input XOR gate. (That's an eXclusive OR gate.) Table 2-1 shows the function we want to implement in table form (showing our inputs and desired outputs of our neural network shown in Figure 2-1).

TABLE 2-1: The Truth Table (a Three-Input XOR Gate) for the Neural Network

| X1 | X2 | X3 | Y1 |
|---|---|---|---|
| 0 | 0 | 0 | 1 |
| 0 | 0 | 1 | 0 |
| 0 | 1 | 0 | 0 |
| 0 | 1 | 1 | 0 |
| 1 | 0 | 0 | 0 |
| 1 | 0 | 1 | 0 |
| 1 | 1 | 0 | 0 |
| 1 | 1 | 1 | 1 |

An Exclusive Or function returns a 1 only if all the inputs are either 0 or 1.

### The neural-net Python code

We will be using the Python library called NumPy, which provides a great set of functions to help us organize our neural network and also simplifies the calculations.
