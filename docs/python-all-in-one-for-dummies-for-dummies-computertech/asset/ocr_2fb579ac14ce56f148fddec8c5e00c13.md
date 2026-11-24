# # CONVOLUTIONAL NEURAL NETWORKS

CNNs work by scanning images and analyzing them chunk by chunk, say at a 5x5 window that moves by a stride length of two pixels each time until it spans the entire message. It’s like looking at an image using a microscope; you see only a small part of the picture at any one time, but eventually you see the whole picture. Every time we loop through the data is called an epoch.

Going to a CNN network on a Raspberry Pi increased the single epoch time to 1,000 seconds from the 10-seconds epoch we had on the simple two-layer network. And it has a CPU utilization of 352 percent, which means it is using 3.5 cores on the Raspberry Pi, a machine that only has a total of 4. This amounts to a pretty high utilization of the Raspberry Pi 3B+. The little board is using almost 3.8W up from about 1.5W normally.

You can see the complexity of our new network by looking at the `model.summary()` results:

| Layer (type) | Output Shape | Param # |
|---|---|---|
| conv2d (Conv2D) | (None, 150, 150, 32) | 896 |
| max_pooling2d (MaxPooling2D) | (None, 75, 75, 32) | 0 |
| conv2d_1 (Conv2D) | (None, 75, 75, 32) | 9248 |
| max_pooling2d_1 (MaxPooling2D) | (None, 37, 37, 32) | 0 |
| conv2d_2 (Conv2D) | (None, 37, 37, 64) | 18496 |
| max_pooling2d_2 (MaxPooling2D) | (None, 18, 18, 64) | 0 |
| dropout (Dropout) | (None, 18, 18, 64) | 0 |
| flatten (Flatten) | (None, 20736) | 0 |
| dense (Dense) | (None, 64) | 1327168 |
| dropout_1 (Dropout) | (None, 64) | 0 |
| dense_1 (Dense) | (None, 2) | 130 |

Total params: 1,355,938
Trainable params: 1,355,938
Non-trainable params: 0