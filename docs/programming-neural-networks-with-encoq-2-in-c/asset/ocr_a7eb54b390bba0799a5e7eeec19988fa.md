```
Training Elman, Epoch #3 Error:0.9942698094109812
Training Elman, Epoch #4 Error:0.7301339755850338
Training Elman, Epoch #5 Error:0.5093578717358752
...
Training Elman, Epoch #128 Error:0.325490438723773
Training Elman, Epoch #129 Error:0.325490438723773
Training Elman, Epoch #130 Error:0.325490438723773
Training Feedforward, Epoch #0 Error:0.6920831215854877
Training Feedforward, Epoch #1 Error:0.5539242161742655
Training Feedforward, Epoch #2 Error:0.5066387161431593
Training Feedforward, Epoch #3 Error:0.5038926941365289
Training Feedforward, Epoch #4 Error:0.5003584289169437
Training Feedforward, Epoch #5 Error:0.5003584289169437
...
Training Feedforward, Epoch #160 Error:0.49980139111813937
Training Feedforward, Epoch #161 Error:0.49980139111813937
Training Feedforward, Epoch #162 Error:0.49980139111813937
Best error rate with Elman Network: 0.325490438723773
Best error rate with Feedforward Network: 0.49980139111813937
Elman should be able to get into the 30% range.
feedforward should not go below 50%.
The recurrent Elment net can learn better in this case.
If your results are not as good, try rerunning, or perhaps training longer.
```

As you can see, the program attempts to train both a feedforward and an Elman neural network with the temporal XOR data. The feedforward neural network does not learn the data well. The Elman learns better. In this case feedforward neural network gets to 49.9% and Elman neural network gets to 32.5%. The context layer helps considerably.

This program uses random weights to initialize the neural network. If you run it and do not see as good of results, try rerunning. A better set of starting weights can help.

# Creating an Elman Neural Network

Calling the CreateElmanNetwork method creates the Elman neural network in this example. This method is shown here.

```
private BasicNetwork CreateElmanNetwork()
{
    // construct an Elman type network
    ElmanPattern pattern = new ElmanPattern();
```