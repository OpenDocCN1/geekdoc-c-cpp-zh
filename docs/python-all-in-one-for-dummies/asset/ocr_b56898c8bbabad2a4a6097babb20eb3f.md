```
[0.]
[0.]
[0.]
[1.]]
Actual Output from XOR Gate Neural Network:
[[0.98512078]
 [0.04523854]
 [0.04389803]
 [0.01780811]
 [0.02403575]
 [0.04422157]
 [0.04438973]
 [0.94957526]]
Sum Squared Loss:
0.0029591793788578906

Predicted XOR output data based on trained weights:
Expected (X1-X3):
[0. 0. 1.]
Output (Y):
[0.04522651]
```

The expected output of the XNOR function is 0. At the bottom, you see that the expected output is 0.04422615, which is quite close but not quite the expected value of 0. Compare each expected output to the actual output from the network and you'll see that they match pretty closely. Every time you run the program, the results will be slightly different because you initialize the weights with random numbers at the start of the run.

The goal of neural-network training is NOT to get the answer exactly right, but right within a stated tolerance of the correct result. For example, if we said that any output above 0.9 is a 1 and any output below 0.1 is a 0, our network would have given perfect results.

The Sum Squared Loss output value is a measure of all the errors of all the possible inputs.

We graphed the Sum Squared Loss values versus the epoch number, and the result is the graph in Figure 2-4. You can see that the program gets better quite quickly and then tails off.

We can try one more experiment and increase the number of epochs to 100,000. If you do this, you might comment out more of the print statements!