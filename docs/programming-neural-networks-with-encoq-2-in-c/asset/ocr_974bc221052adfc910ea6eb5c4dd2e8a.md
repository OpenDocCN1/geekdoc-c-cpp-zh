using the application. This is done with the **Predict** method, which is shown here.

```
public void Predict(BasicNetwork network)
{
```

We display the heading for the table and begin to loop through the evaluation years.

```
app.WriteLine("Year\tActual\tPredict\tClosed Loop Predict");
for (int year = EVALUATE_START; year < EVALUATE_END; year++)
{
```

We create input into the neural network based on actual data. This will be the actual prediction. We extract 30 years worth of data for the past window.

```
INeuralData input = new BasicNeuralData(WINDOW_SIZE);
for (int i = 0; i < input.Count; i++)
{
 input[i] = this.normalizedSunspots[
 (year - WINDOW_SIZE) + i];
}
```

The neural network is presented with the data, and we retrieve the prediction.

```
INeuralData output = network.Compute(input);
double prediction = output[0];
```

The prediction is saved to the closed-loop array for use with future predictions.

```
this.closedLoopSunspots[year] = prediction;
```

We will now calculate the closed-loop value. The calculation is essentially the same, except that the closed-loop data, which is continually modified, is used. Just as before, we grab 30 years worth of data.

```
for (int i = 0; i < input.Count; i++)
{
 input[i] = this.closedLoopSunspots[
 (year - WINDOW_SIZE) + i];
}
```