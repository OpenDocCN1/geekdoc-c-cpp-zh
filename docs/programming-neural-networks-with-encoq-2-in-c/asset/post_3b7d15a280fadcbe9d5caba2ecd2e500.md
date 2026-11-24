
Next, we create an EncogPersistedCollection object to load the EG file. We will extract a network and training set from this file.

```csharp
EncogPersistedCollection encog =
    new EncogPersistedCollection(Config.FILENAME, FileMode.Open);
INeuralDataSet trainingSet =
    (INeuralDataSet)encog.Find(Config.MARKET_TRAIN);
```

Next, we load the network from the EG file. This network will be used for training.

```csharp
BasicNetwork network =
    (BasicNetwork)encog.Find(Config.MARKET_NETWORK);
```

We are now ready to train the neural network. We will use **ResilientPropagation** training and loop for the number of minutes specified in the **Config** class.

```csharp
IResilientPropagation train =
    new ResilientPropagation(network, trainingSet);

int epoch = 1;
long startTime = DateTime.Now.Ticks;
int left = 0;

do
{
    int running =
        (int)((DateTime.Now.Ticks - startTime)
        / (60000*tickCount) );

    left = Config.TRAINING_MINUTES - running;
    train.Iteration();

    Market.app.WriteLine("Epoch #"
        + epoch + " Error:" + (train.Error * 100.0)
        + "%," + " Time Left: " + left + " Minutes");
    epoch++;
} while ((left > 0) && (train.Error > 0.001));
```

Finally, the neural network is saved back to the EG file.

```csharp
network.Description = "Trained neural network";
encog.Add(Config.MARKET_NETWORK, network);
```

At this point, the neural network is trained. You can run the training again to further train the neural network, or move on to evaluating the neural network. If you train the same neural network again, using resilient propagation, the error rate will initially spike. This is because the resilient propagation algorithm must reestablish proper delta values for training.

## Evaluating the Neural Network

We are now ready to evaluate the neural network. We will use the trained neural network from the last section and see how well it performs on actual current stock market data. The **MarketPredict** class contains all of the evaluation code. This class is shown in Listing 10.4.

## Listing 10.4: Evaluating the Neural Network

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using Encog.Util.Logging;
using System.IO;
using Encog.Persist;
using Encog.Neural.Networks;
using Encog.Neural.NeuralData.Market;
using Encog.Neural.Data;
using Encog.Neural.NeuralData;
using Encog.Neural.NeuralData.Market.Loader;

namespace Encog.Examples.Market
{
    public class MarketPredict
    {
        public enum Direction
        {
            up,
            down
        };

        public Direction DetermineDirection(double d)
        {
            if (d < 0)
                return Direction.down;
            else
                return Direction.up;
        }
    }
}
```

```csharp
public MarketNeuralDataSet GrabData()
{
    IMarketLoader loader = new YahooFinanceLoader();
    MarketNeuralDataSet result =
        new MarketNeuralDataSet(
            loader,
            Config.INPUT_WINDOW,
            Config.PREDICT_WINDOW);
    MarketDataDescription desc =
        new MarketDataDescription(
            new TickerSymbol(Config.TICKER),
            MarketDataType.ADJUSTED_CLOSE,
            true,
            true);
    result.AddDescription(desc);

    DateTime end = DateTime.Now;
    DateTime begin = end.AddDays(-60);

    result.Load(begin, end);
    result.Generate();

    return result;
}
```

```csharp
public void Run()
{
    Logging.StopConsoleLogging();

    if (!File.Exists(Config.FILENAME))
    {
        Market.app.WriteLine(
            "Can't read file: " + Config.FILENAME);
        return;
    }

    EncogPersistedCollection encog =
        new EncogPersistedCollection(
            Config.FILENAME, FileMode.Open);
    BasicNetwork network =
        (BasicNetwork)encog.Find(Config.MARKET_NETWORK);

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

There are two important methods that are used during the evaluation process. The first is the **DetermineDirection** class. We are not attempting to determine the actual percent change for a security, but rather, which direction it will move the next day.

```csharp
public Direction DetermineDirection(double d)
{
    if (d < 0)
        return Direction.down;
    else
        return Direction.up;
}
```

This method simply returns an enumeration that specifies whether the stock price moved up or down.

We will need some current market data to evaluate against. The **GrabData** method obtains the necessary market data. It makes use of a **MarketNeuralDataSet**, just as the training does, to obtain some market data. This method is shown here.

```csharp
public MarketNeuralDataSet GrabData()
{
```

Just like the training data generation, market data is loaded from a **YahooFinanceLoader** object.

```csharp
IMarketLoader loader = new YahooFinanceLoader();
MarketNeuralDataSet result =
    new MarketNeuralDataSet(
        loader,
        Config.INPUT_WINDOW,
        Config.PREDICT_WINDOW);
```

We create exactly the same data description as was used for training. We want the adjusted close for the specified ticker symbol. We also want the data both for past and future. We will feed the past data to the neural network and see how well the output matches the future data.

```csharp
MarketDataDescription desc =
```

```csharp
new MarketDataDescription(
new TickerSymbol(Config.TICKER),
MarketDataType.ADJUSTED_CLOSE,
true,
true);
result.AddDescription(desc);
```

We need to choose what date range we would like to evaluate the network. We will grab the last 60 days worth of data.

```csharp
DateTime end = DateTime.Now;
DateTime begin = end.AddDays(-60);
```

The market data is now loaded and generated by using the Load method call.

```csharp
result.Load(begin, end);
result.Generate();
return result;
```

The resulting data is returned to the calling method. Now that we have covered the support methods, we will see how the actual training occurs. The method Run performs the actual evaluation. This method is shown below.

```csharp
public void Run()
{
Logging.StopConsoleLogging();
```

First, we make sure that the Encog EG file exists.

```csharp
if (!File.Exists(Config.FILENAME))
{
Market.app.WriteLine(
"Can't read file: " + Config.FILENAME);
return;
}
```

```csharp
EncogPersistedCollection encog =
new EncogPersistedCollection(
Config.FILENAME, FileMode.Open);
```

Then, we load the neural network from the EG file. This is the neural network that was trained in the previous section.

```csharp
BasicNetwork network =
    (BasicNetwork)encog.Find(Config.MARKET_NETWORK);

if (network == null)
{
    Market.app.WriteLine(
        "Can't find network resource: "
        + Config.MARKET_NETWORK);
    return;
}
```

We load the market data with which we will use to evaluate the network. This is done using the **GrabData** method discussed earlier in this section.

```csharp
MarketNeuralDataSet data = GrabData();
```

As we perform the evaluation, we will keep count of how many cases we examined, as well as how many were correct.

```csharp
int count = 0;
int correct = 0;
```

We begin looping over all of the market data we loaded.

```csharp
foreach (INeuralDataPair pair in data)
{
```

We retrieve one training pair and obtain the actual data as well as what was predicted. We get the predicted data by running the network using the **Compute** method.

```csharp
INeuralData input = pair.Input;
INeuralData actualData = pair.Ideal;
INeuralData predictData = network.Compute(input);
```

We now retrieve the actual and predicted data and calculate the difference. This is how far off the neural network was on predicting the actual price change.

```csharp
double actual = actualData.Data[0];
double predict = predictData.Data[0];
double diff = Math.Abs(predict - actual);
```
