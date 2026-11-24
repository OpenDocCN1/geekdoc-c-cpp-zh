At this point we do not wish to actually load the individual images. We will simply make note of the image, by saving an ImagePair object. The ImagePair object links the image to its output neuron index number. The ImagePair class is not something built into Encog. It is a structure used by this example to map the images.

```
```csharp
this.imageList.Add(new ImagePair(image, idx));
```
```

Finally, we display a message that tells us that the image has been added.

```
```csharp
this.app.WriteLine("Added input image:" + image);
}
```
```

Once the images have all been added, we know how many output neurons we have. We can now create the actual neural network. Creating the neural network is handled in the next section.

# # Creating the Network

The Network command is implemented by the ProcessInput method. This method is shown here.

```
```csharp
private void ProcessNetwork()
{
```
```

We will begin by downsampling the images. We will loop over every ImagePair previously created.

```
```csharp
this.app.WriteLine("Downsampling images...");
```
```

```
```csharp
foreach (ImagePair pair in this.imageList)
{
```
```

We create a new BasicNeuralData to hold the ideal output for each of the output neurons.

```
```csharp
INeuralData ideal = new BasicNeuralData(this.outputCount);
```
```

The output neuron that corresponds to the identity of the image currently being trained will be set to 1. All other output neurons will be set to -1.

```
```csharp
int idx = pair.Identity;
for (int i = 0; i < this.outputCount; i++)
```
```