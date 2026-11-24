
We will add a single input field and a single output field. The input will come from an array, and the output will be ranged mapped between the high and low values.

```
norm.AddInputField(
    inField = new InputFieldArray1D(true, SUNSPOTS));
norm.AddOutputField(
    new OutputFieldRangeMapped(inField, lo, hi));
```

The output will be to a one-dimensional array, named **normalizedSunspots.**

```
norm.Storage = new NormalizationStorageArray1D(
    normalizedSunspots);
```

Calling the **Process** method begins the normalization.

```
norm.Process();
```

Once the normalization is complete, the array should be copied to the closed-loop array.

```
for (int i = 0; i < SUNSPOTS.Length; i++)
    this.closedLoopSunspots[i] =
        this.normalizedSunspots[i];
}
```

Initially, the closed-loop array starts out the same as the regular prediction. However, its predictions will be used to fill this array.

Now that the sunspot data has been normalized, it should be converted to temporal data. Calling the **GenerateTraining** method, which is shown below, does this.

```
public INeuralDataSet GenerateTraining()
{
```

We will have a single data description. Because we already normalized the data, this will be of type RAW. This data description will be used for both input, and prediction, as the last two parameters specify. Finally, we add this description to the dataset.

```
TemporalDataDescription desc =
    new TemporalDataDescription(
        TemporalDataDescription.Type.RAW, true, true);
    result.AddDescription(desc);
```

It is now necessary to create all of the data points. We will loop between the starting and ending year. These are the years that are used to train the neural network. Other years will be used to test the neural network's predictive ability.

```
for (int year = TRAIN_START; year < TRAIN_END; year++)
{
```

Each data point will have only one value. We are using a single value to predict the sunspots. The sequence is the year, because we have only one sunspot sample per year.

```
TemporalPoint point = new TemporalPoint(1);
    point.Sequence = year;
```

The one value we are using is the normalized number of sunspots. This number is both what we use to predict, from past values, as well as what we hope to predict in the future.

```
point.Data[0] = this.normalizedSunspots[year];
    result.Points.Add(point);
}
```

Finally, we generate the training set and return it.

```
result.Generate();
    return result;
```

The data is now ready for training. This dataset is trained using resilient propagation. This process is the same as we have done many times earlier in this book. Once training is complete we will attempt to predict sunspots using the application. This is done with the **Predict** method, which is shown here.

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

## Using the Encog Market Dataset

Encog also includes a dataset specifically designed for stock market data. This dataset is capable of downloading data from external sources. Currently, the only external source included in Encog is Yahoo Finance. The Encog market dataset is built on top of the temporal dataset. Most classes in the Encog market dataset descend directly from corresponding classes in the temporal data set.

The following classes make up the Encog Market Dataset package:

- MarketDataDescription
- MarketDataType
- MarketError
- MarketNeuralDataSet
- MarketPoint
- TickerSymbol

The MarketDataDescription class represents one piece of market data that is part of either the past or future window. It descends from the **TemporalDataDescription** class. It consists primarily of a **TickerSymbol** object and a **MarketDataType** enumeration. The ticker symbol specifies the security we are to include, and the **MarketDataType** specifies the type of data, from this security, that we would like to use. The types of data available are listed below.

- **OPEN** - The market open for the day.
- **CLOSE** - The market close for the day.
- **VOLUME** - The volume for the day.
- **ADJUSTED_CLOSE** - The adjusted close. Adjusted for splits and dividends.
- **HIGH** - The high for the day.
- **LOW** - The low for the day.

These are the market data types criteria currently supported by Encog. They are all represented inside of the **MarketDataType** enumeration.

The **MarketNeuralDataSet** class is descended from the **TemporalNeuralDataSet**. This is the main class you will deal with when creating market-based training data for Encog. This class is an Encog dataset, and can be trained from. If any errors occur, the **MarketError** exception will be thrown.

The **MarketPoint** class descends from the **TemporalPoint**. You will usually not deal with this object directly, as you will usually have Encog download market data for you from Yahoo Finance. The following code shows the general format for using the **MarketNeuralDataSet** class. First we must create a loader. Currently, the **YahooFinanceLoader** is the only public loader available for Encog.

```
IMarketLoader loader = new YahooFinanceLoader();
```

Next, we create the market dataset. We pass the loader, as well as the size of the past and future windows.

```
MarketNeuralDataSet market = new MarketNeuralDataSet(
    loader,
    [past window size],
    [future window size] );
```

Next we create a **MarketDataDescription** object. To do this we specify the ticker symbol and data type we need. The last two true values at the end specify that this item is used both for past and predictive purposes.

```
MarketDataDescription desc = new MarketDataDescription(
[ticker], [data type needed], true, true);
```

We add this data description to the dataset.

```
market.AddDescription(desc);
```

We can add additional descriptions as needed. Next, we load the market data and generate the training data.

```
market.Load( [begin date], [end date] );
market.Generate();
```

As you can see from the code, the beginning and ending dates must be specified. This tells Encog the range from which to generate training data.

## Application to the Stock Market

We will now look at an example of applying Encog to stock market prediction. This program attempts to predict the direction of a single stock based on past performance. This is a very simple stock market example, and is not meant to offer any sort of investment advice.

We will begin by seeing how to run this example. There are three distinct modes in which this example can be run, depending on the command line argument that was passed. These arguments are summarized below.

- **generate** – Download financial data and generate training file.
- **train** – Train the neural network.
- **evaluate** – Evaluate the neural network.

To begin the example you should run the main class, which is named **MarketPredict**. In the following sections we will see how this example generates data, trains, and then evaluates the resulting neural network.
