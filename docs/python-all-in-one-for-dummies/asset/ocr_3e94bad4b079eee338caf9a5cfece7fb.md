# # CONVOLUTIONAL NEURAL NETWORKS

Convolutional neural networks (CNNs) work by scanning images and analyzing them chunk by chunk, in a 5x5 pixel window that moves by a length of two pixels each time until it spans the entire image. It’s like looking at an image using a microscope; you see only a small part of the picture at any one time, but eventually you scan the entire picture. You then move on to the next image in the data set. Every time you loop through all the data, you complete an _epoch_.

Using a CNN neural network on the Raspberry Pi increased the single epoch time to 1,000 seconds versus 10 seconds on the simple two-layer network, which is 100 times slower. And the analysis program has a CPU utilization of 352 percent, which means it’s using 3.5 cores on the Raspberry Pi, a machine that has only 4 cores. (You can think of each core as a smaller computer.) This amounts to a very high CPU utilization of the Raspberry Pi 4B. The little Raspberry Pi consumes almost 3.8W while running our neural network, up from about 1.5W normally.

Using a simple two-layer neural network on the cats and dog dataset did not work well; we achieved about a 51 percent detection rate, and 50 percent is as good as guessing randomly. We needed a more complex neural network that would work better on complex images, so we decided to use a standard six-layer CNN (convolutional neural network) instead. We then changed the model layers in our program to use the six-level convolutional layer model. You just have to love how easy Keras and TensorFlow makes it to dramatically change a neural network. (For more about Keras, flip back to the section about building a Python neural network in TensorFlow in Book 4, Chapter 2.)

You can see the complexity of our new network by looking at the `model.summary()` results:

| Layer (type) | Output Shape | Param # |
|---|---|---|
| conv2d_2 (Conv2D) | (None, 150, 150, 32) | 896 |
| max_pooling2d (MaxPooling2D) | (None, 75, 75, 32) | 0 |
| conv2d_1 (Conv2D) | (None, 75, 75, 32) | 9248 |
| max_pooling2d_1 (MaxPooling2D) | (None, 37, 37, 32) | 0 |
| conv2d_2 (Conv2D) | (None, 37, 37, 64) | 18496 |