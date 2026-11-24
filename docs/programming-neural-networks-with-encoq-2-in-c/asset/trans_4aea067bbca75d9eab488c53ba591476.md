

## 生成训练数据

第一步是生成训练数据。该示例将下载大约八年的财务信息用于训练。下载和处理这些信息需要一些时间。数据被下载并写入Encog EG文件。类MarketBuildTraining提供此功能。MarketBuildTraining类如清单10.2所示。

### 清单10.2：生成训练数据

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

此类执行的所有工作都在名为 **Run** 的方法中。此方法如下所示。

```
public void Run()
{
    Logging.StopConsoleLogging();
}
```

此方法首先创建一个 **YahooFinanceLoader** 来加载请求的财务数据。

```
IMarketLoader loader = new YahooFinanceLoader();
```

将创建一个新的 **MarketNeuralDataSet** 对象，它将使用 **loader** 以及指定的过去和未来窗口大小。默认情况下，程序使用未来窗口大小为一、过去窗口大小为十。这些常数均定义在 **Config** 类中。您可以通过更改 **Config** 类中的任何值来控制网络的结构和训练方式。

```
MarketNeuralDataSet market = new MarketNeuralDataSet(
    loader,
    Config.INPUT_WINDOW,
    Config.PREDICT_WINDOW);
```

程序使用单个市场值来进行预测。它将使用指定证券的调整后收盘价。程序试图预测的证券在 **Config** 类中指定。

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

市场数据现在在指定的开始和结束日期之间加载。稍后的日期将用于评估神经网络的性能。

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

我们将设置训练数据的描述。如果使用Encog Workbench打开训练数据，将显示此描述。

```
market.Description =
    "Market data for: " + Config.TICKER;
```

我们还创建一个网络以保存到EG文件。此网络是一个简单的前馈神经网络，可能具有一个或两个隐藏层。隐藏层的大小在Config类中指定。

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

我们现在创建EG文件，并将网络和训练数据都存储到此文件中。需要注意的是，TemporalDataSet或其任何派生类都将作为BasicNeuralDataSet持久化。只有生成的数据会被保存，而不会保存其他支持对象，例如MarketDataDescription对象。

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

程序的后续阶段（如训练和评估阶段）将使用此文件。

## 训练神经网络

训练神经网络非常简单。网络和训练数据已经创建并存储在EG文件中。训练类只需从EG文件加载这两个资源并开始训练。MarketTrain类执行此操作。此类如清单10.3所示。

### 清单10.3：训练神经网络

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

Run方法执行所有训练。此方法如下所示。

```
public void Run()
{
```

该方法首先验证Encog EG文件是否存在。训练数据和网络将从此处加载。

```
Logging.StopConsoleLogging();

if (!File.Exists(Config.FILENAME))
{
    Market.app.WriteLine(
        "Can't read file: " + Config.FILENAME);
    return;
}
```

