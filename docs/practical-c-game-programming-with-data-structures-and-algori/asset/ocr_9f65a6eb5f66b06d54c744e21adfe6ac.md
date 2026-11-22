The class constructor simply initializes the _Weights array and the _Bias variable with random numbers. The Activate method calculates the output based on the inputs, the weights, and the bias values.

Since a neural network consists of layers, including an input layer, an output layer, and one or more hidden layers, we can define the Layer class as follows:

```
class Layer
{
private:
    vector<Neuron*> _Neurons; //Neurons on this Layer
public:
    Layer(size_t NeuronSize, size_t InputSize);
    vector<Neuron*>& GetNeurons() { return _Neurons; }
};
```

Lastly, we define the NeuralNetwork class. The number of layers and the number of neurons in each layer can be customized based on specific requirements. Additionally, we can declare the Sigmoid and SigmoidDerivative functions as public static members of the class for convenient access:

```
class NeuralNetwork
{
public:
    static float Sigmoid(float x);
    static float SigmoidDerivative(float x);
private:
    vector<Layer*> _Layers; //The hidden and output Layers
    float LearningRate = 0.5f;
    vector<float> ForwardPropagate(vector<float>& Inputs);
    void BackPropagate(vector<float>& Targets);
    void UpdateWeights(vector<float>& Inputs);
public:
    NeuralNetwork(vector<size_t>& LayerSizes, float LearningRate = 0.5f);
    void Train(vector<float>& Inputs, vector<float>& Targets);
    vector<float> Predict(vector<float>& Inputs);
};
```