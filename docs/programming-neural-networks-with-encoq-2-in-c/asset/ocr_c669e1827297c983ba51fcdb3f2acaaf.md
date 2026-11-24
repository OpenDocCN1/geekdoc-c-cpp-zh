```
train.Iteration();
app.WriteLine("Training instar, Epoch #"
+ epoch);
epoch++;
}
```

```
public void TrainOutstar(BasicNetwork network,
INeuralDataSet training)
{
int epoch = 1;

ITrain train = new TrainOutstar(network,
training, 0.1);
for (int i = 0; i < 1000; i++)
{
train.Iteration();
app.WriteLine("Training outstar, Epoch #"
+ epoch);
epoch++;
}
}
```

```
public INeuralDataSet GenerateTraining(double[][] input,
double[][] ideal)
{
INeuralDataSet result = new BasicNeuralDataSet(
input, ideal);
return result;
}
```

```
public double DetermineAngle(INeuralData angle)
{
double result;

result = (Math.Atan2(angle[0], angle[1]) / Math.PI
* 180;
if (result < 0)
result += 360;

return result;
}
```

```
public void Test(BasicNetwork network, String[][]
pattern, double[][] input)
{
```