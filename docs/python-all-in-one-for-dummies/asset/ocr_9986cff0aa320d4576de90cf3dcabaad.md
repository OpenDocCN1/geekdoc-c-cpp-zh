The shape of the accuracy curve tells us that we might have slightly improved the accuracy rate by running more epochs over several hours, but this is good enough for our example. Training loss is an indicator of how many mistakes were made by the neural network during training. Just running more epochs may not improve your accuracy. Eventually, the network may become overfitted and the accuracy numbers will start to go down. Just another example of why machine learning is still an art and not a totally predictive science.

# # Testing the Trained Network

Time to do a test on a cat/dog image that is not in your training or validation set. You’re going to use the trained data from your neural network training session to do a few “cat or dog?” determinations on new pictures that the neural network has not seen.

We chose the cat picture shown in Figure 4–2 because it is a low-contrast, low-quality picture, which should be harder to classify whereas the dog picture, shown in Figure 4–3, is a high-quality picture.

![](bbox=[0.25, 0.49, 0.61, 0.78])

FIGURE 4-2: Panther the cat on salmon.