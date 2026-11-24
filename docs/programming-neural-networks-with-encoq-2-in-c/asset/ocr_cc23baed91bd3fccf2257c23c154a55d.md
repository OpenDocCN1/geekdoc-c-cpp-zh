We obtain the three weight values from the matrix and use the ConvertColor method to convert these to RGB components.

```
```csharp
int red = ConvertColor(
    this.synapse.WeightMatrix[0, index]);
int green = ConvertColor(
    this.synapse.WeightMatrix[1, index]);
int blue = ConvertColor(
    this.synapse.WeightMatrix[2, index]);
```
```

These three components are used to create a new Brush object.

```
```csharp
Color c = Color.FromArgb(red, green, blue);
Brush brush = new SolidBrush(c);
```
```

A filled rectangle is displayed to display the neuron.

```
```csharp
g.FillRectangle(brush, x * CELL_SIZE,
    y * CELL_SIZE, CELL_SIZE, CELL_SIZE);
}
}
```
```

Once the loops complete, the entire weight matrix has been displayed to the screen.

# # Training the Color Matching SOM

The CompetitiveTraining class must be setup so that the neural network will train. However, we first need a neighborhood function. For this example, we are going to use the NeighborhoodGaussianMulti neighborhood function. This neighborhood function is capable of supporting a multi-dimensional Gaussian neighborhood function. The following line of code creates this neighborhood function.

```
```csharp
this.gaussian = new NeighborhoodGaussianMulti(
    SOMColors.WIDTH, SOMColors.HEIGHT);
```
```

The constructor being used here creates a two-dimensional Gaussian neighborhood function. The first two parameters specify the height and width of the grid.