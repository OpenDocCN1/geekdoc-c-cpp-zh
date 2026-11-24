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

validation_generator = datagen.flow_from_directory(directory=valid_data_dir,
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