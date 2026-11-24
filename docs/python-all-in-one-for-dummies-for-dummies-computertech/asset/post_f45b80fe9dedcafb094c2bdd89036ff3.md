
## The results, round 2

This run on the Raspberry Pi 3B+ took about seven hours to complete. The results were as follows:

```
10,000 Image Test accuracy: 0.8601
Prediction Output:
[[5.9128139e-06 9.9997270e-01 1.5691541e-06 8.1393973e-06 1.5611777e-06
7.6594888e-07 5.5174642e-06 2.2484977e-07 3.9045830e-06 5.6885936e-07]]
Our Network has concluded that the image number '15' is a Trouser
```

The key number here is the 10,000-image test accuracy. At 86 percent, it was actually lower than our previous simpler machine-learning neural network (87 percent). Why did this happen? This is probably a case related to “overfitting” (training data. A CNN model such as this can use complex internal models to train many millions of possibilities) and can lead to overfitting, which means the trained network recognizes the training set better but loses the ability to recognize new test data.

Choosing the machine-learning neural network to work with your data is one of the major decisions you will make in your design. However, understanding activation functions, dropout management, and loss functions will also deeply affect the performance of your machine-learning program. Optimizing all these parameters at once is a difficult task that requires research and experience. Some of this is really rocket science!

## Visualizing with MatPlotLib

Now that we have moved to a GUI-based development environment, we are going to run our base code again and do some analysis of the run using MatPlotLib. We are using a Raspberry Pi for these experiments, but you can use a Mac, PC, or another Linux system and basically do the same thing. If you can install TensorFlow, MatPlotLib, and Python on your computer system, you can do these experiments.

To install MatPlotLib on your Raspberry Pi, type pip3 install matplotlib.

We add the history variable to the output of the model.fit to collect data. And then we add MatPlotLib commands to graph the loss and the accuracy from our epochs and then to add figure displays for our two individual image tests. Figure 3-6 shows the results of running this program.

Using nano (or your favorite text editor), open up a file called FMTensorFlowPlot.py, and enter the following code:

```python
import libraries
import numpy as np
import matplotlib.pyplot as plt
import matplotlib.image as mpimg
import seaborn as sns
import tensorflow as tf
from tensorflow.python.framework import ops
from tensorflow.examples.tutorials.mnist import input_data
from PIL import Image

# Import Fashion MNIST
fashion_mnist = input_data.read_data_sets('input/data', one_hot=True)

fashion_mnist = tf.keras.datasets.fashion_mnist

(train_images, train_labels), (test_images, test_labels) = fashion_mnist.
    load_data()

class_names = ['T-shirt/top', 'Trouser', 'Pullover', 'Dress', 'Coat',
               'Sandal', 'Shirt', 'Sneaker', 'Bag', 'Ankle boot']

train_images = train_images / 255.0

test_images = test_images / 255.0

model = tf.keras.Sequential()

model.add(tf.keras.layers.Flatten(input_shape=(28, 28)))
model.add(tf.keras.layers.Dense(128, activation='relu'))
model.add(tf.keras.layers.Dense(10, activation='softmax'))

model.compile(optimizer=tf.train.AdamOptimizer(),
              loss='sparse_categorical_crossentropy',
              metrics=['accuracy'])

history = model.fit(train_images, train_labels, epochs=2)

# Get training and test loss histories
training_loss = history.history['loss']
accuracy = history.history['acc']
# Create count of the number of epochs
epoch_count = range(1, len(training_loss) + 1)

# Visualize loss history
plt.figure(0)
plt.plot(epoch_count, training_loss, 'r--')
plt.plot(epoch_count, accuracy, 'b--')
plt.legend(['Training Loss', 'Accuracy'])
plt.xlabel('Epoch')
plt.ylabel('History')
plt.show(block=False)
plt.pause(0.001)

test_loss, test_acc = model.evaluate(test_images, test_labels)

# run test image from Fashion_MNIST data
img = test_images[15]
plt.figure(1)
plt.imshow(img)
plt.show(block=False)
plt.pause(0.001)

img = (np.expand_dims(img,0))
singlePrediction = model.predict(img, steps=1)
print ("Prediction Output:")
print(singlePrediction)
print()

NumberElement = singlePrediction.argmax()
Element = np.amax(singlePrediction)

print ('Our Network has concluded that the image number 15 is a ' + class_names[NumberElement])

print (str(int(Element*100)) + " % Confidence Level")

print("Test accuracy: ", test_acc)

# read test dress image
imageName = "Dress28x28.JPG"
testImg = Image.open(imageName)

plt.figure(2)
plt.imshow(testImg)
plt.show(block=False)
plt.pause(0.001)
testImg.load()
data = np.asarray( testImg, dtype="float" )

data = tf.image.rgb_to_grayscale(data)
data = data/255.0

data = tf.transpose(data, perm=[2,0,1])

singlePrediction = model.predict(data,steps=1)

NumberElement = singlePrediction.argmax()
Element = np.amax(singlePrediction)
print(NumberElement)
print(Element)
print(singlePrediction)

print("Our Network has concluded that the file "+imageName+" is a "+class_names[NumberElement])
print (str(int(Element*100)) + " % Confidence Level")

plt.show()
```

The results of running this program is shown in Figure 3-6. The window labeled Figure 0 shows the accuracy data for each of the five epochs of the machine learning training, and you can see the accuracy slowly increases with each epoch. The window labeled Figure 1 shows the test picture used for the first recognition test (it found a pair of trousers, which is correct), and finally, the window labeled Figure 2 shows the dress picture, which is still incorrectly identified as a bag, Humph.

![](img/dcee1ad8be3cf272156328b546ca6285_430_0.png)

FIGURE 3-6: Our Raspberry Pi GUI with MatPlotLib visualization.

## Learning More Machine Learning

After seeing how useful Python is in building and experimenting with machine learning and neural networks, you can see how powerful it is. Even though you are just beginning to understand the theory behind a lot of the models you have use, you should feel that you now have a tremendous amount of ability to build and experiment with making machines learn.

Next step? We recommend the following books:

- Machine Learning for Dummies, John Paul Mueller and Luca Massaron
- Deep Learning with Python, Francois Chollet
- And a great beginners overview of the whole AI field: Artificial Intelligence For Dummies, John Paul Mueller and Luca Massaron

Next, we explore using Python with some other AI applications.

## Chapter 4

### Exploring More AI in Python

After reading the previous three chapters, you have learned quite a bit about using some of the basics of artificial intelligence, specifically neural networks and machine learning. There is a lot more to AI than just these two things, though. We could look at advanced searching (not Google searching but rather looking at big problem spaces and trying to figure out solutions to the problem using AI). We could also look at the whole problem of autonomous robotics (which we touch upon in Book 7) but this topic is very complicated.

Instead, in this chapter, we talk about other ways of doing AI software beyond the Raspberry Pi. Remember it took us seven hours to run five epochs of training on our large neural network? Sounds like we could use some bigger iron to accomplish more training in less time. That's what this chapter is about.

## Limitations of the Raspberry Pi and AI

The Raspberry Pi is an inexpensive full-blown computing device. The Raspberry Pi 3B+, which we have used throughout this book, has the following major specifications:

- CPU: Broadcom quad-core 64bit processor @ 1.4GHz
- GPU: Broadcom Videocore-IV
- RAM: 1GB SDRAM
- Networking: Gigabit Ethernet, 802.11b/g/n/ac WiFi
- Storage: SD card

How does this stack up? For a $35 computer, very well. But for a dedicated AI computer, not so much.

The problems are not enough RAM (1GB isn't very much, especially for a Raspberry Pi to do AI) and not a very sophisticated GPU (graphics processing unit). Figure 4-1 shows the Raspberry Pi 3B+ processing chip.

![](img/dcee1ad8be3cf272156328b546ca6285_433_0.png)

FIGURE 4-1: The Raspberry Pi processing chip containing the Videocore-IV.

There are two mitigating circumstances that keep the Raspberry Pi in the running when it comes to doing and experimenting with AI. First of all, you can buy an AI Accelerator that can plug into the USB ports of the Raspberry Pi and secondly, you can use the Raspberry Pi to control processors and AI hardware up on the cloud for all the computationally heavy lifting.
