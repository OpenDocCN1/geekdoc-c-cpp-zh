# The results, round 2

This run on the Raspberry Pi 3B+ took about seven hours to complete. The results were as follows:

```
10,000 Image Test accuracy: 0.8601
Prediction Output:
[[5.9128139e-06 9.9997270e-01 1.5691541e-06 8.1393973e-06 1.5611777e-06
7.6594888e-07 5.5174642e-06 2.2484977e-07 3.9045830e-06 5.6885936e-07]]
Our Network has concluded that the image number '15' is a Trouser
```

The key number here is the 10,000-image test accuracy. At 86 percent, it was actually lower than our previous simpler machine-learning neural network (87 percent). Why did this happen? This is probably a case related to “overfitting” (training data. A CNN model such as this can use complex internal models to train many millions of possibilities) and can lead to overfitting, which means the trained network recognizes the training set better but loses the ability to recognize new test data.

Choosing the machine-learning neural network to work with your data is one of the major decisions you will make in your design. However, understanding activation functions, dropout management, and loss functions will also deeply affect the performance of your machine-learning program. Optimizing all these parameters at once is a difficult task that requires research and experience. Some of this is really rocket science!

# Visualizing with MatPlotLib

Now that we have moved to a GUI-based development environment, we are going to run our base code again and do some analysis of the run using MatPlotLib. We are using a Raspberry Pi for these experiments, but you can use a Mac, PC, or another Linux system and basically do the same thing. If you can install TensorFlow, MatPlotLib, and Python on your computer system, you can do these experiments.

To install MatPlotLib on your Raspberry Pi, type pip3 install matplotlib.

We add the history variable to the output of the model.fit to collect data. And then we add MatPlotLib commands to graph the loss and the accuracy from our epochs and then to add figure displays for our two individual image tests. Figure 3-6 shows the results of running this program.