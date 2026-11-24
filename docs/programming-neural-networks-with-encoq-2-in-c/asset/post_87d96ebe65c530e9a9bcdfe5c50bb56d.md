
The **Greedy** strategy only allows a training iteration to save its weight and threshold changes if the error rate was improved. The **HybridStrategy** allows a backup training method to be used, if the primary training method stagnates. The hybrid strategy will be explained in Chapter 12, "Recurrent Neural Networks". The **ResetStrategy** resets the network if it stagnates. The **SmartLearningRate** and **SmartMomentum** strategies are used with backpropagation training to attempt to automatically adjust momentum and learning rate. The **StopTrainingStrategy** stops training if it has reached a certain level.

The following lines of code add a reset strategy.

```csharp
train.AddStrategy(
new ResetStrategy(strategyError, strategyCycles));
```

If we are trying using the GUI, then we must use **TrainDialog**, otherwise we should use **TrainConsole**.

```csharp
if (String.Compare(strMode, "gui", true) == 0)
{
EncogUtility.TrainDialog(train, this.network, this.training);
}
else
{
int minutes = int.Parse(strMinutes);
EncogUtility.TrainConsole(train, this.network, this.training,
minutes);
}
```

Notify the user that training has stopped by displaying a message such as the one shown below. The training process stops when it is canceled by the dialog, or in the case of GUI mode, has been canceled.

```csharp
app.WriteLine("Training Stopped...");
}
```

Once the neural network is trained, we are ready to recognize images. This is discussed in the next section.

## Recognizing Images

The **WhatIs** command is implemented by the **ProcessWhatIs** method. This method is shown here.

```csharp
public void ProcessWhatIs()
{
```

The **WhatIs** command takes one parameter. The following lines read this parameter.

```csharp
String filename = GetArg("image");
```

The image is then loaded into an **ImageNeuralData** object.

```csharp
Bitmap img = new Bitmap(filename);
ImageNeuralData input = new ImageNeuralData(img);
```

The image is downsampled to the correct dimensions.

```csharp
input.Downsample(this.downsample, false, this.downsampleHeight,
this.downsampleWidth, 1, -1);
```

The downsampled image is presented to the neural network, and we find out what neuron is the winner. The winning neuron is the neuron with the greatest output for the pattern that was presented. This is simple "one-of" normalization, as we discussed in Chapter 6. Chapter 6 also introduced equilateral normalization, which could also be used.

```csharp
int winner = this.network.Winner(input);
this.app.WriteLine("What is: " + filename
+ ", it seems to be: "
+ this.neuron2Identity[winner]);
```

Finally, we display what the neural network recognized the pattern as.

This example demonstrated a simple script-based image recognition program. This application could easily be used as the starting point for other more advanced image recognition applications. One very useful extension that could be made to this application would be the ability to load and save the trained neural network.

## Summary

In this chapter you saw how to use images as input into Encog. Nearly any of the neural network types discussed in this book can be used to recognize images. The classes provided by Encog primarily process the image data into a form that is usable for a neural network, rather than defining the actual structure of the neural network.

The classes provided by Encog for image handling provide several very important functions. Bounds detection and downsampling are two very important image functions that are provided by Encog.

Bounds detection is the process where unimportant parts of an image are trimmed out. Encog supports simple bounds checking where a background of a consistent color can be removed. This prevents the placement of an object, within the input image, from impairing the ability of the neural network to recognize the image. If bounds detection is used, it should not matter if the image to recognize is in the upper left or bottom right corner.

Downsampling is the process where the resolution of an image is decreased. Images can be very high-resolution. They also usually consist of a large amount of color. Encog provides downsampling to deal with both issues. Images can be decreased to a much lower resolution so that we do not need quite as many input neurons to deal with all of the information. Downsampling can also discard color information and deal only with intensity.

So far, all of the neural networks we have seen have been either feedforward or self-organizing maps. Feedforward neural networks form connections in a forward manner. This is not the only type of neural network structure. Connections can also be made backwards, to previous layers. Such neural networks are called recurrent neural networks. In the next chapter you will see how to construct recurrent neural networks with Encog.

## Questions for Review

- 1. Describe the purpose of bounds detection in image processing.

- 2. You are creating a neural network that will recognize images downsampled to 32x32 using RGB encoding. How many input neurons would such a neural network have?

- 3. You are creating a neural network that will recognize images downsampled to 16x16 using intensity only without colors. It should recognize 10 digits. How many input and output neurons would such a neural network have?

- 4. You would like to create a neural network that would recognize the 50 state flags of the United States of America. You would like to use equilateral normalization to represent each of the 50 individual flags. How many output neurons would you have?

- 5. What is the purpose of the reset training strategy in Encog?

- 6. Describe the purpose of downsampling in image processing.

- 7. The methods **Winner** and **Compute** are both available from the **BasicNetwork** class. What is the difference between these two methods?

- 8. What is the purpose of an Encog training strategy?

- 9. You would like to create a neural network that recognizes the following US coins: penny, nickel, dime, quarter, and half-dollar. You have several samples of each coin. How many output neurons would you have, using simple "one-of" normalization? How would you represent multiple samples of each coin?

- 10. You have a high-resolution image that is 10,000 x 10,000 pixels. If you were to downsample it to 16x16 using RGB, how many output neurons would it require?

## Terms

- Bounding Box
- Crop
- Downsample
- Intensity Downsample
- RGB
- RGB Downsample
- Scaling

## Chapter 12: Recurrent Neural Networks

- Implementing a Recurrent Neural Network in Encog
- Understanding Thermal Neural Networks
- Understanding the Elman Neural Network
- Understanding the Jordan Neural Network

We have primarily looked at feedforward neural networks so far in this book. Even the self-organizing map networks only formed forward connections. All connections in a neural network do not need to be forward. It is also possible to create recurrent connections. A recurrent connection is a connection from one layer to either itself, or some other previous layer.

There are a total of four different common recurrent neural network architectures that are directly supported by Encog. These are only the commonly recognized recurrent architectures: there are many additional network architectures that can be supported by combining Encog's layer and synapse types. The four common recurrent neural network types supported by Encog are listed here.

- Boltzmann Machine
- Elman Neural Network
- Hopfield Neural Network
- Jordan Neural Network

Of these neural network types, two of the simplest are the Hopfield and Boltzmann machine neural networks. These are commonly referred to as thermal neural networks, because the energy level of the neural network plays an important role in their operation. Thermal neural networks will be covered in this chapter.

Two more complex types of recurrent neural network are the Elman and Jordan neural networks. They are both similar recurrent neural networks that differ slightly on how the recurrent connection is made. Later in this chapter you learn how to create both an Elman and a Jordan neural network.

All four of these recurrent neural network types will be covered in this chapter. We will begin with the thermal neural network types.
