# # BACKPROPAGATION

In the human brain, learning happens because of the addition of new connections (which are called synapses) and the modification of those connections based on external stimuli.

In AI research, the methods used to propagate from results to previous layers (also called _feedback_) have changed over the years. Some experts think that the latest surge of AI applications and the exit from the last AI winter (see Book 4, Chapter 1 for more on the AI winter) are due to the algorithms and techniques now used for backpropagation.

Backpropagation is a mathematically complex topic. For a more detailed description of the math and how it is used, check out _Machine Learning For Dummies_, by John Paul Mueller and Luca Massaron.

# ## Weights and biases

In Figure 2-1, each of the circles are neurons, and the lines between them are the synapses (connections). Each of the neurons has a weight and bias that the neuron applies to each of its outputs. You can think of weights as how important each neuron is and the bias as what the neuron uses to modify the activation of the output of the neuron. Looking at the network in Figure 2-1, you can see that the full output of this neural network is dependent on only the weights of the connections and the _biases_ (adjusting the neuron threshold up or down) of the neurons themselves. Although the weights affect the steepness of the activation function curve (more on that later), the bias shifts the entire curve to the right or left. The program’s modification of the weights and biases determine the strength of predictions of the individual neurons. Training the neural network involves using the input data to fine-tune the weights and biases.

# ## The activation function

In building your first neural network, an important topic is the activation function. The _activation function_ is the mathematical function that determines whether information passes through (thus activating the neuron) or is stopped by the individual neuron (thus deactivating the neuron). However, you use the function not only as a gate (open or shut) but also to transform the input signal to the neuron in some useful way.

Many types of activation functions are available. For the simple neural network in this chapter, we use one of the most popular ones — the sigmoid function. A sigmoid function has a characteristic S curve, as shown in Figure 2-3.