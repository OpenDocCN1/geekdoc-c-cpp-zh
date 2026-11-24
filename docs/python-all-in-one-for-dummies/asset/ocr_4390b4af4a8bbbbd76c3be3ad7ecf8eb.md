# # This Chapter's Projects: Going to the Dogs

In this chapter, we show you how to build a machine-learning neural network and train it to recognize cats versus dogs. (This is a skill all robots should have.) To train the network, we use TensorFlow and a 1,000-image subset (500 cats and 500 dogs) of the 25,000 images of cats and dogs in the Kaggle Cats and Dogs database. (See Book 5, Chapter 2 for more details on Kaggle.)

TensorFlow is a Python package that supports neural networks and machine learning based on matrices and flow graphs. TensorFlow is similar to NumPy (a Python library that supports large multi-dimensional arrays and a large collection of mathematical functions that operate on these arrays), with one exception: TensorFlow is designed for use in machine-learning and AI applications, so it has libraries and functions designed for those specific applications.

The second project in this chapter uses machine vision to enable your robot to look for a ball and then move toward it like a slow — and dumb — dog. But it is still a good example of what you can do with machine vision using Python.

![](bbox=[0.162, 0.442, 0.222, 0.492])

Refer to Book 4, for examples and information on using TensorFlow in Python and on the Raspberry Pi.

# # Setting Up the First Project

For the Raspberry Pi, go to www.tensorflow.org/install/pip, download TensorFlow, and install it according to the directions.

![](bbox=[0.162, 0.632, 0.222, 0.682])

There are many different types of computers you can use to run TensorFlow. For this chapter, we use a Raspberry Pi 4B with 8GB. You can download a full image (TensorFlow 2.10) for your Bullseye 64-bit image Raspberry Pi 4B SD card by going to www.dummies.com/go/pythonaiofd3e, scrolling down to the Downloads link, and downloading the 2023-09-23-PAIOSDCardv2.zip file.

Use a good-quality 32GB SD card! The default username is “pi” and the default password is “3.14.”

After you install TensorFlow, run the testTF.py and testML.py files from the code for Book 4, Chapter 2 to test! If they complete without an exception (ignore warnings), you’re good.