
```cpp
float _Isloaded; //The cannon is loaded or not
SceneActor* _Fireball; //The Fireball actor
float _FireballDuration = 1.5f; //The fireball's lifetime
float FireballSpeed = 15.0f; //The fireball's speed
public:
int Trained = 0; //Indicates whether the ANN is trained
public:
TurretController(Scene* Scene, SceneActor* Cannon);
~TurretController();
void InitANN(int Method); //1-shadow learning, 2-deep learning
void Train(int Method, int SampleCount = 100000, int epochs = 1);
void Update(float DeltaTime);
};
```

The code snippet above defines the TurretController class, including its variables and member functions such as the constructor, destructor, and the InitANN and Train methods.

Now, let's examine the InitANN function to understand how it initializes the network models for both the shadow learning and DL approaches:

```cpp
void TurretController::InitANN(int Method) {
srand(time(NULL));
if (Method == 1) {
vector<size_t> layerSizes;
layerSizes.push_back(2); //Input Layers: 2 inputs
layerSizes.push_back(1); //Hidden layer: 1 neuron
layerSizes.push_back(1); //Output Layer: 1 neuron
_ANN = new NeuralNetwork(layerSizes, 0.3f, false);
}
else if (Method == 2) {
vector<size_t> layerSizes;
layerSizes.push_back(2); //Input Layers: 2 inputs
layerSizes.push_back(3); //Hidden layer 1: 3 neurons
layerSizes.push_back(3); //Hidden layer 2: 3 neurons
layerSizes.push_back(2); //Output Layers: 2 outputs
_ANN = new NeuralNetwork(layerSizes, 0.1f, true);
}
}
```

The InitANN function initializes the network model based on the selected method:

- Method == 1: This creates a shadow learning model with 2 inputs, 1 output, and a single hidden layer containing just 1 neuron.
- Method == 2: This generates a deep learning model with 2 inputs, 2 outputs, and two hidden layers, each containing 3 neurons.

Further, the constructor of the NeuralNetwork class accepts the following three parameters:

- LayersSizes: Specifies the size of each layer and the number of neurons in each layer, which is used to define the network architecture.
- LearningRate: Controls how quickly the model is adapted to the problem. We will discuss it further in the next section.
- MinusActivation: Refers to the activation function applied to the network. It determines whether the input and output range should be [0,1] (if set to false) or [-1,1] (if set to true).

While the Sigmoid activation function is well-suited for outputs ranging from 0 to 1, certain scenarios require outputs in the range of [-1 to 1]. In such cases, activation functions such as TanH and its derivative, TanHDerivative, are used in this case:

```cpp
static float TanH(float x) {
    return tanh(x);
}

static float TanHDerivative(float x) {
    return 1.0f - x * x;
}
```

Figure 10.7 displays the curve of the TanH activation function. As shown in the figure, when the input value (x) is less than -0.25, the output approaches -1. Conversely, when x exceeds 0.25, the output approaches +1. This function transforms the linear input signal into a non-linear output ranging between -1 and +1. It shows the curve of the TanH activation function.

![](img/175d555d71dc6eb73bedfa229b3f8dfe_364_0.png)

Figure 10.7 - TanH activation function graph

After completing the implementation of all the TurretController member functions, we are ready to begin training the AI model. However, before starting the training process, it’s important to discuss how to control the training and evaluate the results using an appropriate learning rate. We’ll explore this topic next.

## Understanding learning rate, epochs, and training cost

DL neural networks are trained using the gradient descent approach, an iterative learning algorithm that updates the model using a training dataset.

The learning rate is a crucial hyperparameter in neural network training, typically ranging between 0.0 and 1.0. It determines how quickly the model adapts to the problem. Selecting the appropriate learning rate is one of the most critical challenges in training DL models, as it significantly impacts the model’s performance.

When choosing the learning rate, it is also important to learn and understand a little bit more about the two related concepts – batches and epochs:

- Batch size: This is a hyperparameter that represents the number of training samples walked through before updating weights.
- Number of epochs: This is a hyperparameter that represents the total number that the learning process will walk through the entire training dataset.

A smaller learning rate results in smaller updates to the weights during each step, requiring more epochs for training. In contrast, a larger learning rate leads to rapid weight updates, which may cause the model to converge too quickly or even miss the optimal solution, though it typically requires fewer training epochs.

Now that you understand the concepts of adjusting the learning rate, batch size, and epochs to train a model, the next step is to learn how to assess and evaluate your training process effectively. Therefore, it is essential to understand how to achieve your goals with optimal cost. This introduces the concepts of training cost and gradient descent.

## Understanding training cost and gradient descent

During backpropagation in the training of a neural network model, the process of learning involves a technique called gradient descent. This method optimizes the weights and biases by minimizing the cost, which measures the difference between the actual and predicted outputs.

The following formula is commonly used to calculate the cost for one training iteration of weight updates, guiding the model toward achieving the goal of minimized cost:

```
C = \sum_{i=1}^{n} \frac{(\hat{y}_i - y_i)^2}{2}
```

where:

- C is the overall cost
- \hat{y} is the actual target value
- y is the predicted output value

Figure 10.8 illustrates how training iterations progressively descend (repeatedly following the slope or tangent at each point to move toward a lower point) to reach the desired goal:

![](img/175d555d71dc6eb73bedfa229b3f8dfe_365_0.png)

Figure 10.8 - Gradient descent approach

With a solid understanding of training models, let's now explore how the TurretController generates training datasets and utilizes them to train the models.

## Training the models

To train a model, the first step is to obtain training data. Since the turret's control logic can be defined programmatically, we write code to randomly generate two sample training datasets that cover various scenarios, ensuring the turret adheres to the following rules:

- For both Method 1 and Method 2, the turret fires at the player only when the player is within its attack range and firing arc.
- For Method 2, the turret also turns to aim at the player when the player is within its vision range.

First, let's take a closer look at the arguments passed to the Train function of the TurretController class:

```cpp
void Train(int Method, int SampleCount, int epochs);
```

Let's break down the elements as follows:

- Method: A flag set to either 1 or 2, indicating whether the shadow learning model or the DL model will be trained and utilized
- SampleCount: Specifies the number of sample data points to be generated for training
- Epochs: Defines the number of epochs to be used for training the model

For training the shadow learning model, each training data sample consists of two inputs and one output:

- The Distance input is the normalized distance value, ranging from 0 to 1:
- For instance, if the turret's vision range is 30 and the attack range is 15, then a randomly generated distance between 0 and 15 will be normalized to a value between 0 and 0.5.
- If the distance falls between 15 and 30 (or beyond), the normalized value will range from 0.5 to 1.
- The Angle Error input is the normalized angle error:
- For example, if the turret's firing arc is 20 degrees, a randomly generated angle between 0 and 20 will have a normalized value between 0 and 0.11 (calculated as 20/180).
- Any angle outside this range will have a normalized value greater than 0.11, up to 1.
- The Output has two possible values: 1 or 0:
- A value of 1 indicates the turret should fire, while 0 indicates it should not fire.
- This output is determined by evaluating whether the randomly generated distance and angle error meet the firing conditions.

First, let's look at the overall structure of the implementation of the Train function:

```cpp
void Train(int Method, int SampleCount, int epochs) {
vector<float> inputs;
vector<float> targets;
vector<float> sampleData;
vector<vector<float>> dataset;
InitANN(Method);
if (Method == 1) {
//Methods 1 process
}
else if (Method == 2) {
//Method 2 process
}
Trained = Method;
}
```

The Train function performs three main tasks:

1. It first defines four vector datasets used to build the neural network and initializes the network by calling the InitANN function.
2. It then checks the value of Method to determine whether to use Shadow Learning (when Method == 1) or DL (when Method == 2) for training the model.
3. Finally, it sets the Trained flag to the value of the training method, indicating that the model has been successfully trained.
