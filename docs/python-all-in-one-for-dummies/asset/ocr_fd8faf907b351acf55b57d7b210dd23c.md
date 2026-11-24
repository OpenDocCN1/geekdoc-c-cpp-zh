```
```python
# simple activationSigmoid curve as in the book
return 1 / (1 + np.exp(-s))

def activationSigmoidPrime(self, s):
    # First derivative of activationSigmoid
    # calculus time!
    return s * (1 - s)
```
```

Then we save the epoch values of the loss function to a file (for Excel use) and also to save the neural weights:

```
```python
def saveSumSquaredLossList(self,i,error):
    lossFile.write(str(i) + "," + str(error.tolist()) + "\\n")

def saveWeights(self):
    # save this in order to reproduce our cool network
    np.savetxt("weightsLayer1.txt", self.w1, fmt="%s")
    np.savetxt("weightsLayer2.txt", self.w2, fmt="%s")
```
```

Next, we run our neural network to predict the outputs based on the current trained weights:

```
```python
def predictOutput(self):
    print ("Predicted XOR output data based on trained weights: ")
    print ("Expected (X1-X3): " + str(xPredicted))
    print ("Output (Y1): " + str(self.feedForward(xPredicted)))

myNeuralNetwork = Neural_Network()
trainingEpochs = 1000
#trainingEpochs = 100000
```
```

Following is the main training loop that goes through all requested epochs. Change the trainingEpochs variable in the preceding code snippet to vary the number of epochs you would like to train your network:

```
```python
for i in range(trainingEpochs): # train myNeuralNetwork 1,000 times
    print ("Epoch # " + str(i) + "\\n")
    print ("Network Input : \\n" + str(X))
    print ("Expected Output of XOR Gate Neural Network: \\n" + str(y))
    print ("Actual Output from XOR Gate Neural Network: \\n" + \
    str(myNeuralNetwork.feedForward(X)))
    # mean sum squared loss
    Loss = np.mean(np.square(y - myNeuralNetwork.feedForward(X)))
    myNeuralNetwork.saveSumSquaredLossList(i,Loss)
    print ("Sum Squared Loss: \\n" + str(Loss))
    print ("\\n")
    myNeuralNetwork.train(X, y)
```
```