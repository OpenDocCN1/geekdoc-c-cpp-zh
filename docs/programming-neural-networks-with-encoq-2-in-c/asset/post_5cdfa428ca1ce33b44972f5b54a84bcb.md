
colon. There are five commands in all: CreateTraining, Input, Network, Train and WhatIs.

The CreateTraining command creates a new training set. Here you specify the downsample height and width. The type of downsample is also specified. It can be RGB or Brightness.

The Input command inputs a new image for training. Each input command specifies the image, as well as the identity of the image. Multiple images can have the same identity. For example, the above script could have provided a second image of a dime by causing the second Input command to also have the identity of “dime”.

The Network command creates a new neural network for training and recognition. There are two parameters that specify the size of the first and second hidden layers. If you do not wish to have a second hidden layer, specify zero for the hidden2 parameter.

The Train command trains the neural network. The mode specifies whether you want console or GUI training. The minutes parameter specifies how many minutes are required to train the network. This parameter is only used with console training; for GUI training this parameter should be set to zero. The strategy tells the training algorithm how many cycles to wait to reset the neural network if the error level has not dropped below the specified amount.

The WhatIs command accepts an image and tries to recognize it. The example will print the identity of the image that it thought was most similar.

We will now take a look at the image recognition example. This example is shown in Listing 11.2.

## Listing 11.2: The Image Recognition Example

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using Encog.Neural.NeuralData.Image;
using Encog.Neural.Networks;
using Encog.Util.DownSample;
using Encog.Util.Logging;
using System.IO;
using Encog.Neural.Data;
using Encog.Neural.Data.Basic;
using Encog.Util.Simple;
using System.Drawing;
using Encog.Neural.Networks.Training.Propagation.Resilient;
using Encog.Neural.Networks.Training.Strategy;
using ConsoleExamples.Examples;

namespace Encog.Examples.Image
{
    public class ImageNeuralNetwork : IExample
    {
        public static ExampleInfo Info
        {
            get
            {
                ExampleInfo info = new ExampleInfo(
                    typeof(ImageNeuralNetwork),
                    "image",
                    "Image Neural Networks",
                    "Recognize images from a script.");
                return info;
            }
        }

        private IExampleInterface app;

        public void Execute(IExampleInterface app)
        {
            this.app = app;
            Logging.StopConsoleLogging();
            if (this.app.Args.Length < 1)
            {
                this.app.WriteLine(
                    "Must specify command file.  See source for format.");
            }
            else
            {
                // Read the file and display it line by line.
                StreamReader file =
                    new System.IO.StreamReader(this.app.Args[0]);
                while ((line = file.ReadLine()) != null)
                {
                    ExecuteLine();
                }
                file.Close();
            }
        }

        private IList<ImagePair> imageList =
            new List<ImagePair>();
        private IDictionary<String, String>
            args = new Dictionary<String, String>();
        private IDictionary<String, int>
            identity2neuron = new Dictionary<String, int>();
        private IDictionary<int, String> neuron2Identity =
            new Dictionary<int, String>();
        private ImageNeuralDataSet training;
        private String line;
        private int outputCount;
        private int downsampleWidth;
        private int downsampleHeight;
        private BasicNetwork network;
        private IDownSample downsample;

        private int AssignIdentity(String identity)
        {
            if (this.identity2neuron.ContainsKey(
                identity.ToLower()))
            {
                return this.identity2neuron[identity.ToLower()];
            }

            int result = this.outputCount;
            this.identity2neuron[identity.ToLower()] = result;
            this.neuron2Identity[result] = identity.ToLower();
            this.outputCount++;
            return result;
        }

        private void ExecuteCommand(String command,
            IDictionary<String, String> args)
        {
            if (command.Equals("input"))
            {
                ProcessInput();
            }
            else if (command.Equals("createtraining"))
            {
                ProcessCreateTraining();
            }
            else if (command.Equals("train"))
            {
                ProcessTrain();
            }
            else if (command.Equals("network"))
            {
                ProcessNetwork();
            }
            else if (command.Equals("whatis"))
            {
                ProcessWhatIs();
            }
        }

        public void ExecuteLine()
        {
            int index = this.line.IndexOf(':');
            if (index == -1)
            {
                throw new EncogError(
                    "Invalid command: " + this.line);
            }

            String command = this.line.Substring(
                0, index).ToLower().Trim();
            String argsStr = this.line.Substring(
                index + 1).Trim();
            String[] tok = argsStr.Split(',');
            this.args.Clear();
            foreach (String arg in tok)
            {
                int index2 = arg.IndexOf(':');
                if (index2 == -1)
                {
                    throw new EncogError("Invalid command: "
                        + this.line);
                }
                String key = arg.Substring(
                    0, index2).ToLower().Trim();
                String value = arg.Substring(index2 + 1).Trim();
                this.args[key] = value;
            }
            ExecuteCommand(command, this.args);
        }

        private String GetArg(String name)
        {
            String result = this.args[name];
            if (result == null)
            {
                throw new EncogError("Missing argument "
                    + name + " on line: "
                    + this.line);
            }
            return result;
        }

        private void ProcessCreateTraining()
        {
            String strWidth = GetArg("width");
            String strHeight = GetArg("height");
            String strType = GetArg("type");

            this.downsampleHeight = int.Parse(strWidth);
            this.downsampleWidth = int.Parse(strHeight);

            if (strType.Equals("RGB"))
            {
                this.downsample = new RGBDownsample();
            }
            else
            {
                this.downsample =
                    new SimpleIntensityDownsample();
            }

            this.training =
                new ImageNeuralDataSet(
                    this.downsample, false, 1, -1);
            this.app.WriteLine("Training set created");
        }

        private void ProcessInput()
        {
            String image = GetArg("image");
            String identity = GetArg("identity");
            int idx = AssignIdentity(identity);

            this.imageList.Add(new ImagePair(image, idx));
            this.app.WriteLine("Added input image:" + image);
        }

        private void ProcessNetwork()
        {
            this.app.WriteLine("Downsampling images...");

            foreach (ImagePair pair in this.imageList)
            {
                INeuralData ideal =
                    new BasicNeuralData(this.outputCount);
                int id = pair.Identity;
                for (int i = 0; i < this.outputCount; i++)
                {
                    if (i == idx)
                        ideal.Data[i] = 1;
                    else
                        ideal.Data[i] = -1;
                }

                try
                {
                    Bitmap img = new Bitmap(pair.File);
                    ImageNeuralData data =
                        new ImageNeuralData(img);
                    this.training.Add(data, ideal);
                }
                catch (Exception e)
                {
                    this.app.WriteLine("Error loading: "
                        + pair.File
                        + ", " + e.Message);
                }
            }

            String strHidden1 = GetArg("hidden1");
            String strHidden2 = GetArg("hidden2");

            if (this.training.Count == 0)
            {
                app.WriteLine(
                    "No images to create network for.");
                return;
            }

            this.training.Downsample(
                this.downsampleHeight, this.downsampleWidth);

            int hidden1 = int.Parse(strHidden1);
            int hidden2 = int.Parse(strHidden2);

            this.network = EncogUtility.SimpleFeedForward(
                this.training.InputSize, hidden1, hidden2,
                this.training.IdealSize, true);
            app.WriteLine("Created network: "
                + this.network.ToString());
        }

        private void ProcessTrain()
        {
            if (this.network == null)
                return;

            String strMode = GetArg("mode");
            String strMinutes = GetArg("minutes");
            String strStrategyError = GetArg("strategyerror");
            String strStrategyCycles = GetArg("strategycycles");

            this.app.WriteLine(
                "Training Beginning... Output patterns="
                + this.outputCount);
        }
    }
}
```
