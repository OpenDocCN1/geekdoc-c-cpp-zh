```
validation_generator = datagen.flow_from_directory(directory=valid_data_dir,
    target_size=(img_width, img_height),
    classes=['dogs', 'cats'],
    class_mode='binary',
    batch_size=32)
```

Now we build the neural network that forms the basis of the machine-learning model. It is a six-layer neural network:

```
# build model

model = tf.keras.Sequential()
```

The first layer is a 2D convolutional neural network that starts to extract features from the photograph. We are using the RELU (rectified linear unit) as the neuron activation function. This is quite common:

```
model.add(Conv2D(32, (3, 3), input_shape=(150, 150, 3), padding='same', activation='relu'))
```

This next layer, MaxPooling2D, simplifies the features found in the previous layer:

```
model.add(MaxPooling2D(pool_size=(2, 2)))
```

Next, another two layers of convolutional neural networks are added, each followed by a pooling layer:

```
model.add(Conv2D(32, (3, 3), padding='same', activation='relu'))
model.add(MaxPooling2D(pool_size=(2, 2)))

model.add(Conv2D(64, (3, 3), activation='relu', padding='same'))
model.add(MaxPooling2D(pool_size=(2, 2)))
```

One of the problems with neural networks is called “overfitting” — when the machine matches the data too closely such that the network won’t match any new, slightly different pictures. Dropout layers help here by randomly setting input units to zero. We are removing 25 percent of the input units in this layer:

```
model.add(Dropout(0.25))
```