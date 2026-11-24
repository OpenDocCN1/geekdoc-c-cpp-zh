
![](img/ec6a40196ba6c0ab28d228afc7eab7d9_278_0.png)

Figure 18.1 (a) A one-neuron perceptron ANN for linear regression. (b) The data points. (c) Cost against the number of epochs. The cost reduces to almost zero after just 30 epochs. (d) The line of best fit for the data.

```
# Generate the data.
x_train = np.linspace(0, 50, 50)
y_train = np.linspace(0, 50, 50)
x_train += np.random.uniform(-4, 4, 50)  # Add noise to the data.
y_train += np.random.uniform(-4, 4, 50)
plt.rcParams["font.size"] = "18"
n = len(x_train)         # Number of data points.
plt.scatter(x_train , y_train , marker = "+")
plt.xlabel("x")
plt.ylabel("y")
plt.title("Training Data")
plt.show()
# Set up the neural network.
layer0 = tf.keras.layers.Dense(units=1, input_shape=[1])
model = tf.keras.Sequential([layer0])
model.compile(loss="mean_squared_error",
              optimizer=tf.keras.optimizers.Adam(0.1))
history = model.fit(x_train, y_train, epochs=100, verbose=False)
plt.rcParams["font.size"] = "18"
plt.xlabel('Epochs')
plt.ylabel("Cost")
plt.plot(history.history["loss"])
plt.show()
# Display the results.
weights = layer0.get_weights()
weight = weights[0][0]
bias = weights[1]
print('weight: {} bias: {}'.format(weight, bias))
y_learned = x_train * weight + bias
plt.rcParams['font.size'] = "18"
plt.scatter(x_train, y_train, marker = "+" , label = "Training Data")
plt.plot(x_train,y_learned,color="red",label="Line of Best Fit")
plt.legend()
plt.xlabel("x")
plt.ylabel("y")
plt.show()
```

## 18.3 XOR LOGIC GATE IN TENSORFLOW

An ANN for the XOR logic gate is shown in Figure 16.4(a) and the corresponding truth table is given in Figure 16.4(b). The second simple example of the chapter shows how to use TensorFlow to train an ANN for an XOR logic gate.

### Example 18.3.1.

Use TensorFlow and Keras to train an ANN for the XOR logic gate. Recall that this problem is not linearly separable, so you need more than one layer in the ANN.

Solution. Program_18b.ipynb lists the Python code for the ANN for the XOR logic gate. The necessary libraries are loaded and the training data and target data are set. Next, Keras is used to set up the ANN, we have a sequential model which is a linear stack of layers. There are eight neurons in layer one, eight in layer two, and one in the output layer. This configuration gives good results for relatively low numbers of epochs. A new activation function is introduced in this program, namely the rectified linear activation function (ReLU) and the sigmoid activation function is used for the output neuron. The ReLU activation function is a piecewise linear function and its graph is displayed in Figure 18.2(a). For completeness, the graphs of three other activation functions defined in Keras are included in Figure 18.2. The reader will be asked to plot these graphs and their derivatives in the exercises at the end of the chapter.

```
# Program_18b.ipynb: TensorFlow for the XOR Logic Gate.
import numpy as np
import matplotlib.pyplot as plt
import tensorflow as tf
from tensorflow import keras
```

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_280_0.png)

Figure 18.2 Some activation functions used by Keras: (a) ReLU. (b) Leaky ReLU. (c) Sigmoid, see equation (17.2). (d) Tanh, see equation (17.3).

```
training_data = np.array([[0,0] , [0,1] , [1,0] , [1, 1] ], "float32")
target_data = np.array([[0] , [1] , [1] , [0]] , "float32")
model = tf.keras.models.Sequential()
model.add(tf.keras.layers.Dense(8 , activation = "relu"))
model.add(tf.keras.layers.Dense(8 , activation = "relu"))
model.add(tf.keras.layers.Dense(1 , activation = "sigmoid"))
model.compile(loss="mean_squared_error", \
              optimizer=tf.keras.optimizers.Adam(0.1), \
              metrics=["accuracy"])
hist = model.fit(training_data,target_data,epochs=500,verbose=1)
print(model.predict(training_data).round())
val_loss, val_acc = model.evaluate(training_data, target_data)
print(val_loss, val_acc)
loss_curve = hist.history["loss"]
acc_curve = hist.history["accuracy"]
plt.plot(loss_curve , label="Loss")
plt.plot(acc_curve , label="Accuracy")
plt.xlabel("Epochs")
plt.legend()
plt.show()
for layer in model.layers:
    print(layer.get_config(), layer.get_weights())
```

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_281_0.png)

Figure 18.3 Output from Program_18b.ipynb, the loss and accuracy curves.

The program is run over 500 epochs and the output is a plot of the accuracy and loss curves. See Figure 18.3. Setting **verbose=1**, means that the output is printed on every epoch. To switch this off simply set **verbose=0**. The final command line prints out the values of the biases and weights for all of the layers. The reader will be asked to investigate the configuration of the ANN in the exercises at the end of the chapter. Figure 16.4(a) shows that one hidden layer with two neurons, and one output neuron is sufficient for the XOR logic gate problem, however, it may not be the most efficient ANN.

## 18.4 BOSTON HOUSING DATA IN TENSORFLOW AND KERAS

The Boston housing data was introduced in Chapter 17 when discussing the perceptron and machine learning. In this section, TensorFlow is used to build more complex ANNs, and it is shown that this generally leads to overfitting for this particular problem.

### Example 18.4.1.

Use TensorFlow and Keras on the Boston housing data to see how the structure of an ANN affects the results.

Solution. Program_18c.ipynb lists four separate models for the Boston housing data. In the first case, one neuron is used, as in Example 16.3.1, there are 1000 epochs, and the validation split is 0.2, meaning that 80% of the data is used to train the network, and 20% is used to test the network. Figure 18.4(a) shows that there is good agreement between the training data and the test data. For the second model, ten neurons are introduced in a hidden layer and the validation split remains at 20%. The results are displayed in Figure 18.4(b), and there is clearly a split between the loss curves, indicating some overfitting. For the third model, 100 neurons are introduced

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_282_0.png)

Figure 18.4 Using TensorFlow and Keras on ANNs for the full Boston housing data, loss curves for training and test data: (a) Model 1: One neuron and 20% of the data is used to test. There is no overfitting. (b) Model 2: Ten neurons in a hidden layer and 20% of the data is used to test. There is some overfitting as the loss curves are separated. (c) Model 3: One hundred neurons in each of two hidden layers and 20% of the data is used to test. There is some overfitting. (d) Model 4: One hundred neurons in each of two hidden layers and 90% of the data is used to test. This is the worst set of results with the test data curve moving away from the training data curve.

in hidden layer one and 100 neurons are inserted in hidden layer 2. The validation split remains at 20%. The results are displayed in Figure 18.4(c), and there is clearly a split between the loss curves, indicating some overfitting. Finally, in model 4, the same ANN is used as in model 3, however, the validation split is set at 90%. Figure 18.4(d) shows the worst set of results, where the validation data is actually moving away from the curve for the training data.

```
# Program_18c.ipynb: TensorFlow programs for Boston housing data.
import tensorflow as tf
from tensorflow import keras
import numpy as np
import matplotlib.pyplot as plt
# Import the data through Keras.
from keras.datasets import boston_housing
(x_train, y_train), (x_test, y_test)=boston_housing.load_data(path=\
"boston_housing.npz",test_split=0,seed=113)
# Model 1: One neuron, no overfitting.
model = keras.Sequential([keras.layers.Dense(1, input_dim=13,
                                             kernel_initializer="normal")])
# Model 2: Overfitting due to too many neurons.
# model = keras.Sequential([
#     keras.layers.Dense(10, input_dim=13, kernel_initializer="normal", \
#                      activation="relu"),
#     keras.layers.Dense(1, input_dim=13, kernel_initializer="normal")])
# Model 3: Overfitting due to too many layers and neurons.
# model = keras.Sequential([
#     keras.layers.Dense(100, input_dim=13, kernel_initializer="normal", \
#                      activation="relu"),
#     keras.layers.Dense(100, kernel_initializer="normal", \
#                      activation="relu"),
#     keras.layers.Dense(1, input_dim=13, kernel_initializer="normal")])
# Model 4: Validation split: 90% of data used to test.
# Change validation_split to 0.9 in hist.
# model = keras.Sequential([
#     keras.layers.Dense(100, input_dim=13, kernel_initializer="normal", \
#                      activation="relu"),
#     keras.layers.Dense(100, kernel_initializer="normal", \
#                      activation="relu"),
#     keras.layers.Dense(1, input_dim=13, kernel_initializer="normal")])
model.compile(loss="mean_squared_error", optimizer= \
              tf.keras.optimizers.Adam(0.01))
hist=model.fit(x_train, y_train, epochs=1000, validation_split=0.2, \
               verbose=0)
epochs = 1000
plt.rcParams["font.size"] = "18"
plt.plot(range(epochs), hist.history["loss"], range(epochs), \
         hist.history["val_loss"])
plt.xlabel("Number of Epochs")
plt.ylabel("Loss")
plt.show()
```

Keras is an API designed for human beings, it is relatively simple to use, flexible and incredibly powerful. Table 18.1 lists some Keras API features. Readers are asked to go through each item in the exercises at the end of the chapter.

Within the Keras web pages readers will find plenty of examples in computer vision, NLP, structured data, time series, audio, generative deep learning, reinforcement learning, graph data and quick Keras recipes. Users of Keras are also encouraged to add their own examples.

## EXERCISES

- 18.1 Create simple TensorFlow programs for the logical AND and OR gate ANNs introduced in Chapter 16.
