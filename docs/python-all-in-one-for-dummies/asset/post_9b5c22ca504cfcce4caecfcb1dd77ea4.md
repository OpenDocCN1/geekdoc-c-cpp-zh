
Reinforcement learning: In this type of algorithm, software takes actions based on a cumulative reward. The algorithm does not assume knowledge of an exact mathematical model and is used when exact models are unavailable. Reinforcement learning is the most complex area of machine learning and the one that might be most fruitful in the future. Experimenting with reinforcement learning is the area of robotic vision interpretation research using machine learning that is of great interest to co-author John Shovic.

Next, we jump into doing machine learning with Python.

## Creating a Machine-Learning Network for Detecting Clothes Types

We use TensorFlow and Keras and the freely available training database called Fashion-MNIST (Modified National Institute of Standards and Technology) to build some machine-learning examples and look at their results. (For more about TensorFlow and Keras, refer to Chapter 2 of this minibook.) The database contains 60,000 fashion products from ten categories. It contains data in 28x28 pixel format, with 6,000 items in each category, as shown in Figure 3-1.

Fashion-MNIST uses a MNIST-format (a collection of grayscale images with a resolution of 28 x 28 pixels) fashion database of 60,000 images classified into ten types of apparel:

- 0: t-shirt/top
- 1: trouser
- 2: pullover
- 3: dress
- 4: coat
- 5: sandal
- 6: shirt
- 7: sneaker
- 8: bag
- 9: ankle boot

![](img/7f07dcc8ee929b72c94844fa5e6c32d1_415_0.png)

We use the same five-step approach we used to build layered networks with Keras in Chapter 2 of this minibook.

- 1. Load and format your data.
- 2. Define your neural network model and layers.
- 3. Compile the model.
- 4. Fit and train your model.
- 5. Evaluate the model.

## Setting up the software environment

Most of the action in this chapter is, as usual, in the command line, because you still have to type code and run software. However, we're going to display some graphics on the screen and use Matplotlib to evaluate what the machine-learning program is doing, so start a GUI (graphics user interface) if you haven't already.

If you're using a headless Raspberry Pi, either add a keyboard, mouse, and monitor or bring up VNC (virtual network computer) to use your computer monitor as a display for a second computer — the Raspberry Pi, in this case. Many links on the web describe how to do this and how to bring up the GUI on your main computer. For a great source of tutorials on setting up the software and connecting the Raspberry Pi, visit www.raspberrypi.org. You can download an SD Card image for the Raspberry Pi 4B running Bullseye with all the software installed by going to www.dummies.com/go/pythonaiodf3e, scrolling down to the Downloads link, and downloading this file:

```
2023-09-23-PIA10SDCardv2.zip
```

We use VNC on a headless Raspberry Pi in this chapter. Figure 3-2 shows the GUI running on the Raspberry Pi (actually running VNC, but you can't tell from this image).

![](img/7f07dcc8ee929b72c94844fa5e6c32d1_416_0.png)

FIGURE 3-2: A Full GUI on the Raspberry Pi.

> If you're missing any of the Python libraries that we use in this example, search the web for instructions on installing them on your machine. Every setup is a little different. For example, if you're missing seaborn, search installing seaborn python library on your machine). If you search seaborn for the Raspberry Pi, you'll find "sudo pip3 install seaborn." By the way, I (John) used ChatGPT to get a set of directions for installation, and the answer was way too general and even disclaimed the accuracy at the bottom of the instructions. Interesting.

## Getting the data from the Fashion-MNIST dataset

Getting the data is easy, although it will take a while to first load it on your computer. The data is loaded to your computer from statements in the code as shown a bit later. After you run the program for the first time, it will use the Fashion-MNIST data copied to your computer.

## Training the network

You will train your machine-learning neural network using all 60,000 images of clothes: 6,000 images in each of the ten categories.

## Testing the network

Your trained network will be tested with three different sets of data:

- A set of 10,000 test photos (unclassified, that is not in the training data) from the Fashion_MNIST dataset
- A selected image from the Fashion_MNIST dataset
- A photo of a woman's dress

This first version of the program will run a test on 10,000 unclassified files from the Fashion_MNIST database.

The Python code using TensorFlow, NumPy, and Keras to perform analysis on the Fashion_MNIST network follows. Using nano (or your favorite text editor), open the FMTensorFlowStart.py file and enter the following code:

```
# import libraries
import os
os.environ["PROTOCOL_BUFFERS_PYTHON_IMPLEMENTATION"]="python"
import numpy as np
import matplotlib.pyplot as plt
import matplotlib.image as mpimg
import seaborn as sns
import tensorflow as tf
from tensorflow.python.framework import ops
from PIL import Image

# Import Fashion MNIST
fashion_mnist = tf.keras.datasets.fashion_mnist
(train_images, train_labels), (test_images, test_labels) \
= fashion_mnist.load_data()

class_names = ["T-shirt/top", "Trouser",
"Pullover", "Dress", "Coat",
"Sandal", "Shirt", "Sneaker", "Bag", "Ankle boot"]

train_images = train_images / 255.0

test_images = test_images / 255.0

model = tf.keras.Sequential()

model.add(tf.keras.layers.Flatten(input_shape=(28,28)))
model.add(tf.keras.layers.Dense(128, activation="relu" ))
model.add(tf.keras.layers.Dense(10, activation="softmax" ))

model.compile(optimizer= tf.optimizers.Adam(),
loss="sparse_categorical_crossentropy",
metrics=["accuracy"])

model.fit(train_images, train_labels, epochs=5)

# test with 10,000 images
test_loss, test_acc = model.evaluate(test_images, test_labels)

print('10,000 image Test accuracy:', test_acc)
```

## Breaking down the code

If you read the description of the TensorFlow and Keras program in Chapter 2, this code should look familiar. In this section, we break the code down into our familiar five-step Keras process.

The following os.environ statement fixes an incompatibility with the protobuf library in some versions of TensorFlow. It may not be necessary for your computer, depending on how you installed TensorFlow. Next, we import all the libraries needed to run the example two-layer model. Note that TensorFlow includes Keras by default. And once again our friend NumPy is the preferred way of handling matrices:

```
# import libraries
import os
os.environ["PROTOCOL_BUFFERS_PYTHON_IMPLEMENTATION"]="python"
import numpy as np
import matplotlib.pyplot as plt
import matplotlib.image as mpimg
import seaborn as sns
import tensorflow as tf
from tensorflow.python.framework import ops
from PIL import Image
```

## Step 1: Load and format the data

In contrast to the example in Chapter 2 of this minibook, this time we're using the built-in dataset reading capability. The program knows what this data is because of the import statement from tensorflow.examples.tutorials.mnist in the preceding code:

```
# Import Fashion MNIST
fashion_mnist = tf.keras.datasets.fashion_mnist
(train_images, train_labels), (test_images, test_labels) \
= fashion_mnist.load_data()
```

Next, we give some descriptive names to the ten classes in the Fashion_MNIST data:

```
class_names = ["T-shirt/top", "Trouser",
"Pullover", "Dress", "Coat",
"Sandal", "Shirt", "Sneaker", "Bag", "Ankle boot"]
```

Then we change the grayscale values of each of the images' pixels from 0-255 to 0.0-1.0 so that the network can work with values between 0 and 1:

```
train_images = train_images / 255.0
test_images = test_images / 255.0
```

## Step 2: Define the neural network model and layers

Keras makes it very easy to add neural layers and change their sizes and activation functions. In our example, we also apply a bias to our activation function (relu), in this case with softmax, for the final output layer:

```
model = tf.keras.Sequential()
model.add(tf.keras.layers.Flatten(input_shape=(28,28)))
```
