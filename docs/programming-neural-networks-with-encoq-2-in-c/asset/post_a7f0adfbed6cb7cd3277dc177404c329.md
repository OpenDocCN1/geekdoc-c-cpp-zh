
We also calculate the direction the network predicted security takes, as well as the direction the security actually took.

```
Direction actualDirection = DetermineDirection(actual);
Direction predictDirection = DetermineDirection(predict);
```

If the direction was correct, then increment the correct count by one. Either way, increment the total count by one.

```
if (actualDirection == predictDirection)
    correct++;
    count++;
```

### Display the results for each case examined.

```
Market.app.WriteLine("Day " + count + ":actual="
+ ",actual=" + "(" + " + actualDirection + ")"
+ ",predict=" + "(" + " + predictDirection + ")"
+ ",diff=" + diff);
```

### Finally, display stats on the overall accuracy of the neural network.

```
double percent = (double)correct / (double)count;
Market.app.WriteLine("Direction correct:"
+ correct + "/" + count);
Market.app.WriteLine("Directional Accuracy:"
+ percent + "%");
```

The following code snippet shows the output of this application when launched once. Because it is using data preceding the current date, the results will be different when you run it. These results occur because the program is attempting to predict percent movement on Apple Computer's stock price.

```
Day 1:actual=0.05 (up),predict=-0.09 (up),diff=0.1331431391626865
Day 2:actual=-0.02 (down),predict=0.15 (down),diff=0.1752316137707985
Day 3:actual=-0.04 (down),predict=-0.08 (down),diff=0.0418588896364293
Day 4:actual=0.04 (up),predict=-0.13 (up),diff=0.167230163960771
Day 5:actual=0.04 (up),predict=0.08 (up),diff=0.041364210497886064
Day 6:actual=-0.05 (down),predict=-0.15 (down),diff=0.09856291235302134
Day 7:actual=0.03 (up),predict=0.02 (up),diff=0.0121349208067498
Day 8:actual=0.06 (up),predict=0.14 (up),diff=0.07873950162422072
Day 9:actual=0.00 (up),predict=-0.04 (up),diff=0.044884229765456175
Day 10:actual=-0.02 (down),predict=-0.11 (down),diff=0.088003577025357594
Day 11:actual=-0.03 (down),predict=0.10 (down),diff=0.1304932331559785
Day 12:actual=0.03 (up),predict=-0.00 (up),diff=0.03830226924277358
Day 13:actual=-0.04 (down),predict=-0.03 (down),diff=0.006017023124087514
Day 14:actual=0.01 (up),predict=-0.00 (up),diff=0.011094798099546017
Day 15:actual=-0.07 (down),predict=0.10 (down),diff=0.1634993352860712
Day 16:actual=0.00 (up),predict=0.09 (up),diff=0.08529079398874763
Day 17:actual=0.01 (up),predict=0.08 (up),diff=0.07476901867409716
Day 18:actual=-0.05 (down),predict=0.10 (down),diff=0.14462998342498684
Day 19:actual=0.01 (up),predict=0.01 (up),diff=0.0053944458622837204
Day 20:actual=-0.02 (down),predict=0.16 (down),diff=0.17692298105888082
Day 21:actual=0.01 (up),predict=0.01 (up),diff=0.003908063600862748
Day 22:actual=0.01 (up),predict=0.05 (up),diff=0.04043842368088156
Day 23:actual=-0.00 (down),predict=0.05 (down),diff=0.05856519756505361
Day 24:actual=-0.01 (down),predict=-0.01 (down),diff=0.0031913517175624975
Day 25:actual=0.06 (up),predict=0.03 (up),diff=0.02967685979492382
Day 26:actual=0.04 (up),predict=-0.01 (up),diff=0.05155871532643232
Day 27:actual=-0.02 (down),predict=-0.09 (down),diff=0.06931714317358993
Day 28:actual=-0.02 (down),predict=-0.04 (down),diff=0.019323500655091908
Day 29:actual=0.02 (up),predict=0.06 (up),diff=0.04364949212592098
Day 30:actual=-0.02 (down),predict=-0.06 (down),diff=0.036886336426948246
Direction correct:18/30
Directional Accuracy:60.00%
```

Here, the program had an accuracy of 60%, which is actually very good for this simple neural network. I've seen accuracy rates in the 30 to 40 percent range, when this program was run at different intervals.

This is a very simple stock market predictor. By no means should it be used for any sort of actual investing. It shows the foundation of how you structure a neural network to predict market direction.

## Summary

In this chapter you saw how Encog could process temporal neural networks. Temporal networks are used to predict something that will occur in the future. The first example in this chapter showed how to use Encog to predict sunspots. The second example showed how to use Encog to attempt to predict stock price movements.

The sunspot example made use of the **TemporalDataSet**: this is a low-level temporal dataset that is designed to model any “window-based” prediction neural network. A past window is used to provide several values to the neural network from which to make predictions. A future window specifies the number of elements the neural network should predict into the future.

The stock market example made use of the **MarketNeuralDataSet** class. This class is based on the **TemporalDataSet**. It extends the **TemporalDataSet** to provide the ability to automatically download financial information from Yahoo Finance. This is a very simple example to show the foundation of applying neural networks to the stock market. Investment decisions should not be made based on this network.

This chapter shows how to use datasets that are specifically designed for predictive neural networks. Encog includes a number of specialized datasets for this purpose. In the next chapter you will see how to use datasets that are specifically designed for images.

## Questions for Review

- 1. Is there any difference in structure between a temporal neural network and the feedforward neural networks that have been used in earlier chapters of this book?
- 2. You would like to attempt to predict the next number in the sequence [1,8,2,5,6,7,8]. You are going to use a past window of 4 and a future window of 2. Do not worry about normalization. What are the first two inputs and ideal elements in your training set.
- 3. What is the purpose of a TemporalDataDescription object?
- 4. What financial data items can Encog currently use for stock market prediction?
- 5. Why is a small, future window size of one is generally acceptable, yet the past window size must be considerably bigger.
- 6. Why will the error rate initially spike when training a neural network using resilient propagation for the second time?
- 7. In what form is any TemporalDataSet training set stored to an EG file?
- 8. What is the purpose of a TemporalPoint object?
- 9. When would you use the RAW type when dealing with a TemporalDataDescription?
- 10. It can be very difficult for a stock market neural network to predict exact price shifts. What is something that is easier to predict, and how is this value calculated?

## Terms

- Future Window
- Past Window
- Temporal Data
- Window

## Chapter 11: Using Image Data

- Processing Images
- Finding the Bounds
- Downsampling
- Using the Image Dataset

Using images and image recognition in neural networks is very common. In this chapter we will see how to use images with Encog. By using the same feedforward and self-organizing maps, as seen in earlier chapters, we can create neural networks that recognize certain images. Specialized datasets simply make it easier to get image data into the neural network.

Encog provides specialized datasets to make it easier to process different types of data. The same type of underlying neural network handles each type. Actually getting the data converted to a form that is usable by the neural network can be a challenge. In the last chapter you saw how the **TemporalNeuralDataSet** and **MarketDataSet** classes made it easier to process temporal and market data.

This chapter will introduce the **ImageNeuralDataSet**. This class can accept a list of images that will be loaded and processed into a form that is useful for Encog. The **ImageNeuralDataSet** is based upon the **BasicNeuralDataSet**, which is really just an array of double values for input and ideal. The **ImageNeuralDataSet** simply adds special functions to load images into arrays of doubles.

There are several important issues to consider when loading image data into a neural network. The **ImageNeuralDataSet** takes care of two important aspects of this. The first aspect is detecting boundaries. It is important to find the boundaries for what you are actually trying to recognize. The second is downsampling. Images are usually formatted in high-resolution and must be downsampled to a consistent lower resolution to be fed to the neural network.
