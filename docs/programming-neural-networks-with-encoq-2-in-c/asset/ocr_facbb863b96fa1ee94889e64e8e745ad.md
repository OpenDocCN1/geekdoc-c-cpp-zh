Here the letter “X” is scaled differently than in the previous image. Figure 11.2 is also off-center. We need to find the bounds of the second letter “X” to properly recognize it. Figure 11.3 shows a bounding box around the letter “X”. Only data inside of the bounding box will be used to recognize the image.

# Figure 11.3: The X with its Bounds Detected

![](bbox=[0.33, 0.25, 0.42, 0.42])

As you can see, the bounds have been detected for the letter “X”. The bounding box signifies that only data inside of that box will be recognized. Now the “X” is in approximately the same orientation as Figure 11.1.

# Downsampling an Image

Even with bounding boxes, images may not be of a consistent size. The letter “X” in Figure 11.3 is considerably smaller than Figure 11.1. When we recognize the image, we will essentially draw a grid over the image and line up each grid cell to an input neuron. To do this, the images must be of a consistent size. Further, most images have a resolution that is too high to be used with a neural network.

Downsampling solves both of these problems. By using downsampling we both reduce the image to a lower resolution and scale all images to a consistent size. To see this in action, consider Figure 11.4. This figure shows the Encog logo at full resolution.