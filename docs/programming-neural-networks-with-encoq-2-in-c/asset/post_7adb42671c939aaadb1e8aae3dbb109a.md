
## Generating Training Data

The first step is to generate the training data. The example is going to download about eight years worth of financial information to train with. It takes some time to download and process this information. The data is downloaded and written to an Encog EG file. The class MarketBuildTraining provides this functionality. The MarketBuildTraining class is shown in Listing 10.2.

### Listing 10.2: Generating Training Data

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using Encog.Util.Logging;
using Encog.Neural.NeuralData.Market;
using Encog.Neural.NeuralData.Market.Loader;
using Encog.Neural.Networks;
using Encog.Neural.Networks.Layers;
using Encog.Persist;
using System.IO;

namespace Encog.Examples.Market
{
    public class MarketBuildTraining
    {
        public void Run()
        {
            Logging.StopConsoleLogging();
            IMarketLoader loader = new YahooFinanceLoader();
            MarketNeuralDataSet market = new MarketNeuralDataSet(
                loader,
                Config.INPUT_WINDOW,
                Config.PREDICT_WINDOW);
            TickerSymbol ticker =
                new TickerSymbol(Config.TICKER);
            MarketDataDescription desc =
                new MarketDataDescription(
                    ticker,
                    MarketDataType.ADJUSTED_CLOSE,
                    true);
            market.AddDescription(desc);
            DateTime begin = new DateTime(
                Config.TRAIN_BEGIN_YEAR,
                Config.TRAIN_BEGIN_MONTH,
                Config.TRAIN_BEGIN_DAY);

            DateTime end = new DateTime(
                Config.TRAIN_END_YEAR,
                Config.TRAIN_END_MONTH,
                Config.TRAIN_END_DAY);

            market.Load(begin, end);
            market.Generate();
            market.Description =
                "Market data for: " + Config.TICKER;

            // create a network
            BasicNetwork network = new BasicNetwork();
            network.AddLayer(new BasicLayer(market.InputSize));
            network.AddLayer(
                new BasicLayer(Config.HIDDEN1_COUNT));
            if (Config.HIDDEN2_COUNT != 0)
            {
                network.AddLayer(
                    new BasicLayer(Config.HIDDEN2_COUNT));
            }
            network.AddLayer(new BasicLayer(market.IdealSize));
            network.Structure.FinalizeStructure();
            network.Reset();

            // save the network and the training
            EncogPersistedCollection encog =
                new EncogPersistedCollection(
                Config.FILENAME, FileMode.Create);
            encog.Create();
            encog.Add(Config.MARKET_TRAIN, market);
            encog.Add(Config.MARKET_NETWORK, network);
        }
    }
}
```

All work performed by this class is in the method named **Run**. This method is shown below.

```
public void Run()
{
    Logging.StopConsoleLogging();
}
```

This method begins by creating a **YahooFinanceLoader** that will load the requested financial data.

```
IMarketLoader loader = new YahooFinanceLoader();
```

A new **MarketNeuralDataSet** object is created that will use the **loader** and a specified size for the past and future windows. By default, the program uses a future window size of one and a past window size of ten. These constants are all defined in the **Config** class. You control how the network is structured and trained by changing any of the values in the **Config** class.

```
MarketNeuralDataSet market = new MarketNeuralDataSet(
    loader,
    Config.INPUT_WINDOW,
    Config.PREDICT_WINDOW);
```

The program uses a single market value from which to make predictions. It will use the adjusted closing price of the specified security. The security that the program is trying to predict is specified in the **Config** class.

```
TickerSymbol ticker =
    new TickerSymbol(Config.TICKER);
MarketDataDescription desc =
    new MarketDataDescription(
        ticker,
        MarketDataType.ADJUSTED_CLOSE,
        true);
market.AddDescription(desc);
```

The market data is now loaded between the specified beginning and ending dates. Later dates will be used to evaluate the neural network's performance.

```
DateTime begin = new DateTime(
    Config.TRAIN_BEGIN_YEAR,
    Config.TRAIN_BEGIN_MONTH,
    Config.TRAIN_BEGIN_DAY);
```

```
DateTime end = new DateTime(
    Config.TRAIN_END_YEAR,
    Config.TRAIN_END_MONTH,
    Config.TRAIN_END_DAY);
```

```
market.Load(begin, end);
market.Generate();
```

We will set the description of the training data. This will be displayed if the training data is ever opened with the Encog Workbench.

```
market.Description =
    "Market data for: " + Config.TICKER;
```

We also create a network to save to the EG file. This network is a simple feedforward neural network that may have one or two hidden layers. The sizes of the hidden layers are specified in the Config class.

```
BasicNetwork network = new BasicNetwork();
network.AddLayer(new BasicLayer(market.InputSize));
network.AddLayer(new BasicLayer(Config.HIDDEN1_COUNT));
if (Config.HIDDEN2_COUNT != 0)
{
    network.AddLayer(new BasicLayer(Config.HIDDEN2_COUNT));
}
network.AddLayer(new BasicLayer(market.IdealSize));
network.Structure.FinalizeStructure();
network.Reset();
```

We now create the EG file and store both the network and training data to this file. It is important to note that TemporalDataSet or any of its derived classes will persist as a BasicNeuralDataSet. Only the generated data will be saved, not the other support objects, such as the MarketDataDescription objects.

```
EncogPersistedCollection encog =
    new EncogPersistedCollection(
    Config.FILENAME, FileMode.Create);
```

```
encog.Create();
encog.Add(Config.MARKET_TRAIN, market);
encog.Add(Config.MARKET_NETWORK, network);
```

Later phases of the program, such as the training and evaluation phases, will make use of this file.

## Training the Neural Network

Training the neural network is very simple. The network and training data have already been created and stored in an EG file. All that the training class needs to do is load both of these resources from the EG file and begin training. The MarketTrain class does this. This class is shown in Listing 10.3.

### Listing 10.3: Training the Neural Network

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.IO;
using Encog.Util.Logging;
using Encog.Persist;
using Encog.Neural.NeuralData;
using Encog.Neural.Networks;
using Encog.Neural.Networks.Training;
using Encog.Neural.Networks.Training.Propagation.Resilient;

namespace Encog.Examples.Market
{
    public class MarketTrain
    {
        const int tickCount = 10000;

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
            INeuralDataSet trainingSet =
                (INeuralDataSet)encog.Find(Config.MARKET_TRAIN);
            BasicNetwork network =
                (BasicNetwork)encog.Find(Config.MARKET_NETWORK);

// train the neural network
ITrain train =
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
        + epoch + " Error: " + (train.Error * 100.0)
        + "%," + " Time Left: " + left + " Minutes");
    epoch++;
} while ((left >= 0) && (train.Error > 0.001));

network.Description = "Trained neural network";
encog.Add(Config.MARKET_NETWORK, network);
        }
    }
}
```

The method Run performs all of the training. This method is shown here.

```
public void Run()
{
```

The method begins by verifying whether the Encog EG file is present. Training data and the network will be loaded from here.

```
Logging.StopConsoleLogging();

if (!File.Exists(Config.FILENAME))
{
    Market.app.WriteLine(
        "Can't read file: " + Config.FILENAME);
    return;
}
```
