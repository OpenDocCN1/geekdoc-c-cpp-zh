A neural network basically has three layers:

+   * **Input layer:** This layer receives the raw data or inputs, such as images, text, or numbers.
+   * **Hidden layers:** These layers process the input data through mathematical operations and extract patterns or features. A network can have multiple hidden layers, and the term deep learning refers to networks with many such layers.
+   * **Output layer:** This layer outputs the final result based on the input data, such as an image, a text, or a set of values.

Let's explore an example to dissect a simple shadow learning neural network—a neural network that contains only one hidden layer—with two input values, a single output value, and the hidden layer containing just one neuron:

![](bbox=[0.23, 0.36, 0.77, 0.56])

Figure 10.1 - A simple neural network

Based on the concept shown in Figure 10.1, we can define the Neuron class in C++ as follows:

```
class Neuron {
private:
    vector<float> _Weights; //Weights for the inputs
    float _Error; //Error
    float _Activation; //Activation
    float _Output; //Output
    float _Bias; //Bias
public:
    Neuron(size_t InputSize);
    void Activate(vector<float> inputs);
public:
    vector<float>& GetWeights() { return _weights; }
```