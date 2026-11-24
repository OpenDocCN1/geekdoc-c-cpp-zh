We compute the output.

```
output = network.Compute(input);
double closedLoopPrediction = output[0];
```

Finally, we display the closed-loop prediction, the regular prediction and the actual value.

```
app.WriteLine((STARTING_YEAR + year)
    + "\t"
    + Format.FormatDouble(
        this.normalizedSunspots[year], 4)
    + "\t" + Format.FormatDouble(prediction, 4)
    + "\t" +
    Format.FormatDouble(closedLoopPrediction, 4));
}
```

This will display a list of all of the sunspot predictions made by Encog. In the next section we will see how Encog can automatically pull current market information and attempt to predict stock market directions.

# Using the Encog Market Dataset

Encog also includes a dataset specifically designed for stock market data. This dataset is capable of downloading data from external sources. Currently, the only external source included in Encog is Yahoo Finance. The Encog market dataset is built on top of the temporal dataset. Most classes in the Encog market dataset descend directly from corresponding classes in the temporal data set.

The following classes make up the Encog Market Dataset package:

+   * MarketDataDescription
+   * MarketDataType
+   * MarketError
+   * MarketNeuralDataSet
+   * MarketPoint
+   * TickerSymbol

The MarketDataDescription class represents one piece of market data that is part of either the past or future window. It descends from the