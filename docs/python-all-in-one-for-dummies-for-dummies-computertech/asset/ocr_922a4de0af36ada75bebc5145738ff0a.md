# Results of the training and evaluation

I ran my program on the Raspberry Pi 3B+. You can safely ignore the code mismatch warnings and the future deprecation announcements at this point.

Here are the results of the program:

```
Epoch 1/5
60000/60000 [==============================] - 44s 726us/step - loss: 0.5009 -
acc: 0.8244
Epoch 2/5
60000/60000 [==============================] - 42s 709us/step - loss: 0.3751 -
acc: 0.8652
Epoch 3/5
60000/60000 [==============================] - 42s 709us/step - loss: 0.3359 -
acc: 0.8767
Epoch 4/5
60000/60000 [==============================] - 42s 709us/step - loss: 0.3124 -
acc: 0.8839
Epoch 5/5
60000/60000 [==============================] - 42s 709us/step - loss: 0.2990 -
acc: 0.9015
10000/10000 [==============================] - 4s 404us/step
10,000 Image Test accuracy: 0.873
```

Fundamentally, the test results are saying that with our two-layer neural machine-learning network, we are classifying 87 percent of the 10,000-image test database correctly. We upped the number of epochs to 50 and increased this to only 88.7 percent accuracy. Lots of extra computation with little increase in accuracy.

# Testing a single test image

Next is to test a single image (see Figure 3-3) from the Fashion_MNIST database. Add this code to the end of your program and rerun the software:

```
from test_image from Fashion_MNIST data
img = test_images[15]
img = (np.expand_dims(img, 0))
singlePrediction = model.predict(img, steps=1)
print ("Prediction Output")
print(singlePrediction)
print()
NumberElement = singlePrediction.argmax()
Element = np.amax(singlePrediction)
```