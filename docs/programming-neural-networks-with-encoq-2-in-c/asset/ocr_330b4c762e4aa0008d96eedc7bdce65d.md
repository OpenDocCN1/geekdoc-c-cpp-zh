Once the network has been created, we access the ART1Logic class. We will deal directly with this class while using the ART1 network. The pattern hides the complexity of creating the network. If you would like to see how the network was actually constructed, refer to Appendix C.

```
ART1Logic logic = (ART1Logic)network.Apply;
```

We will loop over all of the sample patterns and present them to the network. As they are presented to the network, it will learn to group them. To do this we begin by looping over every provided pattern.

```
for(int i=0;i<PATTERN.length;i++) {
```

We obtain holders for both the input and output from the neural network. The input initializes from the pattern array.

```
BiPolarNeuralData dataIn = new
BiPolarNeuralData(this.input[i]);
BiPolarNeuralData dataOut = new
BiPolarNeuralData(OUTPUT_NEURONS);
```

Calling the Compute method of the logic class determines the group the pattern is placed.

```
logic.Compute(dataIn, dataOut);
```

If there was a winning neuron, then the pattern was successfully grouped.

```
if (logic.HasWinner)
{
    app.WriteLine(PATTERN[i] + " - " + logic.Winner);
}
else
{
    app.WriteLine(PATTERN[i] + " - new Input and all Classes exhausted");
}
```

If there was no winner, the input pattern was not close enough to an existing group, and there are no additional groups to form. Creating more output neurons would increase the group count and would help this situation.

Here you can see the output from this program.