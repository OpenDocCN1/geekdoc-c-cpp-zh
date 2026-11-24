# # Checking the results of the training and evaluation

We ran our program on the Raspberry Pi 3B+. (A Raspberry Pi 4B is at least took about 90 seconds. And our brand new Raspberry Pi 5 should take this down to about 30 seconds. Pretty good for a $50 computer!) You can safely ignore the code mismatch warnings and the future deprecation announcements at this point.

Here are the results of the program:

```
Epoch 1/5
60000/60000 [==============================] - 44s 726us/step - loss:
0.5009 - acc: 0.8244
Epoch 2/5
60000/60000 [==============================] - 42s 708us/step - loss:
0.3751 - acc: 0.8652
Epoch 3/5
60000/60000 [==============================] - 42s 708us/step - loss:
0.3359 - acc: 0.8767
Epoch 4/5
60000/60000 [==============================] - 42s 707us/step - loss:
0.3124 - acc: 0.8839
Epoch 5/5
60000/60000 [==============================] - 42s 708us/step - loss:
0.2906 - acc: 0.8915
10000/10000 [==============================] - 4s 404us/step
10,000 image Test accuracy: 0.873
```

Fundamentally, the test results are saying that with our two-layer neural machine-learning network, we’re classifying 87 percent of the 10,000-image test database correctly. When we upped the number of epochs to 50, the accuracy increased to only 88.7 percent — so lots of extra computation time brought little increase in accuracy.

# ## Testing a single test image

After reviewing the results of the training and evaluation of your network, it’s a good idea to test a single image from the Fashion_MNIST database, which is shown in Figure 3-3. This will give you more confidence in the results. Add the following code code to the end of your program and rerun the software:

```
#run test image from Fashion_MNIST data
img = test_images[15]
img = (np.expand_dims(img, 0))
```