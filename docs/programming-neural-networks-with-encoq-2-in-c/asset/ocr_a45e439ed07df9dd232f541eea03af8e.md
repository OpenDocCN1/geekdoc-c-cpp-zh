```
INeuralData output = network.Compute(pair.Input);
```

We now display the ideal output, as well as the actual output for the neural network.

```
Console.WriteLine(pair.Input[0] + ","
+ pair.Input[1]
+ ", actual=" + output[0] + ",ideal="
+ pair.Ideal[0]);
}
```

The output from this neural network is shown here.

```
Epoch #1 Error:0.504998283847474
Epoch #2 Error:0.504948046227928
Epoch #3 Error:0.5028968616826613
Epoch #4 Error:0.5034596686580215
Epoch #5 Error:0.5042340438643891
Epoch #6 Error:0.5034282078077391
Epoch #7 Error:0.501959999394481
Epoch #8 Error:0.5014532303103851
Epoch #9 Error:0.5016773751196401
Epoch #10 Error:0.5016348354128658
...
Epoch #3340 Error:0.01000800225100623
Epoch #3341 Error:0.010006374293649473
Epoch #3342 Error:0.01000474710532496
Epoch #3343 Error:0.010003120685432222
Epoch #3344 Error:0.010001495033371149
Epoch #3345 Error:0.009999870148542572
Neural Network Results:
0.0,0.0, actual=0.010977229866756638,ideal=0.0
1.0,0.0, actual=0.99056719667356761,ideal=1.0
0.0,1.0, actual=0.989931152973507,ideal=1.0
1.0,1.0, actual=0.009434016119752921,ideal=0.0
```

First, you will see the training epochs counting upwards and decreasing the error. The error starts out at 0.50, which is just above 50%. At epoch 3,345, the error has dropped below one percent and training can stop.

The program then evaluates the neural network by cycling through the training data and presenting each training element to the neural network. You will notice from the above data that the results do not exactly match the ideal results. For instance the value 0.0109 does not exactly match 0.0.