![](bbox=[0.25, 0.08, 0.87, 0.42])

FIGURE 4-12: Missing balls for other targets.

# OTHER TASKS FOR THE ROBOT

As part of a more sophisticated Python brain on the PiCar-B, you can do a number of things with neural networks and other AI techniques. Here are a few examples:

+   * **Focus only on cats:** Retrain the Cats and Dogs network to focus only on cats, lumping everything else into a “not cat” category. You can use the neural network you trained earlier in this chapter because the Cat and Dog training image set tends to classify anything that doesn’t look like a cat as a dog.

+   * **Check if Santa is here:** Grab a frame once in a while from the streaming video from the Raspberry Pi and check with a neural network trained on Santa images to determine whether Santa is here for Christmas. Impossible! No, wait. It’s been done in a cool series of articles at https://www.pyimagesearch.com/2017/12/18/keras-as-deep-learning-raspberry-pi/.

+   * **Use Alexa to control your robot:** Use the power of the Amazon Alexa program to order your robot around. If you’d like to see how to connect your Raspberry Pi to Alexa to do this type of project, check out the e-book Voice Time: Connecting Your Raspberry Pi to the Amazon Alexa by John Shovic.