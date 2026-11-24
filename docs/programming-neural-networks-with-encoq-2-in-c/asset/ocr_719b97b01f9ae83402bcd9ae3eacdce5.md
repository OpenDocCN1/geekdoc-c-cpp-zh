The neighborhood function considers how close a neighbor the output neuron we are training, is from the Best Matching Unit (BMU). For closer neurons, the neighborhood function will be close to one. For distant neighbors the neighborhood function will return zero. This controls how near and far neighbors are trained. We will look at how the neighborhood function determines this in the next section.

The learning rate also scales how much the output neuron will learn. This learning rate is similar to the learning rate used in backpropagation training. However, the learning rate should decrease as the training progresses. This learning rate must decrease monotonically. To decrease monotonically simply means that the function output only decreases or remains the same as time progresses. The output from the function will never increase at any interval as time increases.

# Understanding Neighborhood Functions

The neighborhood function determines to what degree each output neuron should receive training from the current training pattern. The neighborhood function will return a value of one for the Best Matching Unit (BMU). This indicates that it should receive the most training of any neurons. Neurons further from the BMU will receive less training. It is the job of the neighborhood function to determine this percent.

If the output is arranged in only one dimension, then a simple one-dimensional neighborhood function should be used. A single dimension, self organizing map treats the output as one long array of numbers. For instance, a single dimension network might have 100 output neurons, and they are simply treated as a long, single dimension array of 100 values.

A two dimensional SOM might take these same 100 values and treat them as a grid, perhaps a grid of 10 rows and 10 columns. The actual structure remains the same; the neural network has 100 output neurons. The only difference is the neighborhood function. The first would use a single dimensional neighborhood function; the second would use a two dimensional neighborhood function. The function would need to be able to consider this additional dimension and factor it into the distance returned.

It is also possible to have three, four, and even more dimensional functions for the neighborhood function. Two dimensions is the most popular choice.