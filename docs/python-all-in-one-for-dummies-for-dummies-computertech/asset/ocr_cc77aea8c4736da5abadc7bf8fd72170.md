```
model = tf.keras.Sequential()

model.add(tf.keras.layers.Flatten(input_shape=(28, 28)))
model.add(tf.keras.layers.Dense(128, activation='relu'))
model.add(tf.keras.layers.Dense(10, activation='softmax'))
```

# 3. Compile your model.

We are using the loss function sparse_categorical_crossentropy. This function is new to us in this book. It is used when you have assigned a different integer for each clothes category as we have in this example. ADAM (a method for stochastic optimization) is a good default optimizer. It provides a method well suited for problems that are large in terms of data and/or parameters.

```
model.compile(optimizer=tf.train.AdamOptimizer(),
 loss='sparse_categorical_
crossentropy',
 metrics=['accuracy'])
```

Sparse categorical crossentropy is a loss function used to measure the error between categories across the data set. Categorical refers to the fact that the data has more than two categories (binary) in the data set. Sparse refers to using a single integer to refer to classes (0-9, in our example). Entropy (a measure of disorder) refers to the mix of data between the categories.

![](bbox=[0.105, 0.43, 0.205, 0.505])

# 4. Fit and train your model.

I chose the number of epochs as only 5 due to the time it takes to run the model for our examples. Feel free to increase! Here we load the NumPy arrays for the input to our network (the database train_images).

```
model.fit(train_images, train_labels, epochs=5)
```

# 5. Evaluate the model.

The model.evaluate function is used to compare the outputs of your trained network in each epoch and generates test_acc and test_loss for your information in each epoch as stored in the history variable.

```
# test with 10,000 images
test_loss, test_acc = model.evaluate(test_images,
 test_labels)

print('10,000 image Test accuracy: ', test_acc)
```