```
```csharp
if (network == null)
{
    Market.app.WriteLine(
    "Can't find network resource: "
    + Config.MARKET_NETWORK);
    return;
}

MarketNeuralDataSet data = GrabData();

int count = 0;
int correct = 0;
foreach (INEuralDataPair pair in data)
{
    INeuralData input = pair.Input;
    INeuralData actualData = pair.Ideal;
    INeuralData predictData = network.Compute(input);

    double actual = actualData.Data[0];
    double predict = predictData.Data[0];
    double diff = Math.Abs(predict - actual);

    Direction actualDirection =
    DetermineDirection(actual);
    Direction predictDirection =
    DetermineDirection(predict);

    if (actualDirection == predictDirection)
    correct++;
    count++;

    Market.app.WriteLine("Day " + count + ":actual="
    + (actual*100) + " (" + actualDirection + ")"
    + ",predict="
    + (predict*100) + " (" + actualDirection + ")"
    + ",diff=" + diff);
}

double percent = (double)correct / (double)count;
Market.app.WriteLine("Direction correct:"
+ correct + "/" + count);
Market.app.WriteLine("Directional Accuracy:"
+ percent + "%");

}
```
```