
Next, you massage the data into tensors (matrices) for training through your neural network. The cat and dog images are stored in separate directories under data. You change the images into a 150-by-150-pixel format and then load the image data into the training generator in the format needed by the neural network:

```
# load data
img_width = 150
img_height = 150
train_data_dir = 'data/train'
validation_data_dir = 'data/validation'

datagen = ImageDataGenerator(rescale = 1./255)

train_generator = datagen.flow_from_directory(
    directory=train_data_dir,
    target_size=(img_width,img_height),
    classes=['dogs','cats'],
    class_mode='binary',
    batch_size=16)

validation_generator = datagen.flow_from_directory(directory=validation_data_dir,
    target_size=(img_width,img_height),
    classes=['dogs','cats'],
    class_mode='binary',
    batch_size=32)
```

Now you build the six-layer neural network that forms the basis of the machine learning model:

```
# build model
model = tf.keras.Sequential()
```

The first layer is a 2D convolutional neural network that starts to extract features from the photograph. We use ReLU (rectified linear unit) as the neuron activation function. ReLU modifies the output from the summed inputs of a neuron to present it to the neuron. For an easy-to-understand introduction to ReLU and activation functions in general, check out https://machinelearningmastery.com/rectified-linear-activation-function-for-deep-learning-neural-networks/.

```
model.add(Conv2D(32, (3, 3), input_shape=(150, 150, 3), padding='same',
    activation='relu'))
```

The next layer of our CNN, MaxPooling2D, combines the outputs found in the previous layer:

```
model.add(MaxPooling2D(pool_size=(2, 2)))
```

Next, you add another two layers of convolutional neural networks, each followed by a pooling layer. A pooling layer reduces the location sensitivity of a specific feature (such as a cat's nose) by pooling the information in a manner that increases the neural network's capability to see the same feature in other locations in an image.

```
model.add(Conv2D(32, (3, 3), padding='same', activation='relu'))
model.add(MaxPooling2D(pool_size=(2, 2)))
model.add(Conv2D(64, (3, 3), activation='relu', padding='same'))
model.add(MaxPooling2D(pool_size=(2, 2)))
```

One of the problems with neural networks is overfitting, when the machine matches the data too closely such that the network won't match any new, slightly different pictures. Dropout layers help here by randomly setting some data to 0. You are removing 25 percent of the data in this layer:

```
model.add(Dropout(0.25))
```

Now you flatten the data into a one-dimensional array to present it to the 64 neurons in the network at the same time, and then use a final densely connected 64-neuron layer:

```
model.add(Flatten())
model.add(Dense(64, activation='relu'))
```

Next, drop out another 50 percent of the input units to help with overfitting. Again, this seems counterintuitive to remove 50 percent of data after training, but it helps the network recognize pictures that aren't in the training set and properly categorize them:

```
model.add(Dropout(0.5))
```

The output layer, Cat or Dog (flatten model.add in the code), has two outputs. If the CNN finds a cat, the first output will be a 1 and the second output will be a 0. If the CNN finds a dog, the first output will be a 0 and the second output will be a 1:

```
model.add(Dense(2, activation='softmax'))
model.compile(optimizer='adam',
              loss='sparse_categorical_crossentropy',
              metrics=['accuracy'])
print(model.summary())
```

The neural network training on 1,000 cat and dog pictures takes about one hour on a Raspberry Pi 4B (versus over five hours on a Raspberry Pi 3B+):

```
# train model
print('starting training...')
history = model.fit_generator(generator=train_generator,
    steps_per_epoch=2048 / 16, epochs=20,
    validation_data=validation_generator, validation_steps=832/16)
print('training finished!')
```

This next line of code saves the trained neural network model for use later, saving five hours per run! Saving the resulting training is normal for a machine-learning system. Training takes a lot of time, but running the model to categorize new images is fast.

```
# save coefficients
model.save("CatsVersusDogs.trained")
```

We use Matplotlib to generate a graph that shows how accuracy improves with each epoch:

```
# Get training and test loss histories
training_loss = history.history['loss']
accuracy = history.history['acc']
# Create count of the number of epochs
epoch_count = range(1, len(training_loss) + 1)
# Visualize loss history
plt.figure(6)
plt.plot(epoch_count, training_loss, 'r--')
plt.plot(epoch_count, accuracy, 'b--')
plt.legend(['Training Loss', 'Accuracy'])
plt.xlabel('Epoch')
plt.ylabel('History')
plt.grid(True)
plt.show(block=True);
```

## The results

Now after all that neural network training, you can check out the results of running your fully trained network.

Showtime! Run the following command in the Terminal pane:

```
python3 CatsVersusDogsTrain.py
```

It takes about one hour on a Raspberry Pi 4B (versus more than five hours on a Raspberry Pi 3B+) to generate 20 epochs of training and save the results into the CatsVersusDogs.training directory. A snapshot of the last epoch follows:

```
Epoch 20/20
128/128 [==============================] - 894s 7s/step - loss: 0.0996 -
acc: 0.9690 - val_loss: 1.1069 - val_acc: 0.7356
training finished!!
```

You can safely ignore these warnings from TensorFlow, such as:

```
UserWarning: 'Model.fit_generator' is deprecated and will be removed in a
future version. Please use 'Model.fit', which supports generators.
history = model.fit_generator(generator=train_generator,
WARNING:tensorflow:Found untraced functions such as _jit_compiled_convolution_op,
_jit_compiled_convolution_op, _jit_compiled_convolution_op while saving
(showing 3 of 3). These functions will not be directly callable after
loading.
```

These warnings will be fixed in an upcoming version.

In our example, after the one-hour-long training, we achieved an accuracy of
96 percent! Pretty good. Figure 4-1 shows how the accuracy improved during
training. Remember that test directory of images not used for training? You use
those unused but known images for testing how well you're doing.

![](img/7f07dcc8ee929b72c94844fa5e6c32d1_640_0.png)

FIGURE 4-1: Cats and dogs recognition accuracy per epoch.

The shape of the accuracy curve tells us that we might have slightly improved the accuracy rate by running more epochs over several hours, but this is good enough for our example. Training loss is an indicator of how many mistakes were made by the neural network during training. Just running more epochs may not improve your accuracy. Eventually, the network may become overfitted and the accuracy numbers will start to go down. Just another example of why machine learning is still an art and not a totally predictive science.

## Testing the Trained Network

Time to do a test on a cat/dog image that is not in your training or validation set. You’re going to use the trained data from your neural network training session to do a few “cat or dog?” determinations on new pictures that the neural network has not seen.

We chose the cat picture shown in Figure 4-2 because it is a low-contrast, low-quality picture, which should be harder to classify whereas the dog picture, shown in Figure 4-3, is a high-quality picture.

![](img/7f07dcc8ee929b72c94844fa5e6c32d1_641_0.png)

FIGURE 4-2: Panther the cat on salmon.

![](img/7f07dcc8ee929b72c94844fa5e6c32d1_642_0.png)

FIGURE 4-3: Winston the dog.

## The code

The code to use the trained neural network to classify your pictures is even simpler than the code to train the network. Create a file called `singleTestImage.py` and insert the following code:

```
# import libraries
import os
os.environ["PROTOCOL_BUFFERS_PYTHON_IMPLEMENTATION"]="python"
import numpy as np
import tensorflow as tf
from tensorflow.python.framework import ops
from PIL import Image

print("import complete")
# load model

img_width = 150
img_height = 150

class_names = ["Dog", "Cat"]

model = tf.keras.models.load_model("CatsVersusDogs.trained",compile=True)
print(model.summary())

# do cat single image
#imageName = "Cat150x150.jpeg"
```
