# 6. Examine the code for the generateGraphData method, shown here:

```
private void generateGraphData(byte[] data)
{
    double a = pixelWidth / 2;
    double b = a ^ a;
    double c = pixelHeight / 2;
    for (double x = 0; x < a; x++)
    {
        double s = x * x;
        double p = Math.Sqrt(b - s);
        for (double j = -p; j < p; j += 3)
        {
            double r = Math.Sqrt(s + j * j) / a;
            double q = (r - 1) * Math.Sin(24 * r);
            double y = j / 3 + (q * c);
            plotXY(data, (int)(x + pixelWidth / 2), (int)(y + (pixelHeight / 2)));
            plotXY(data, (int)(x + pixelWidth / 2), (int)(y + (pixelHeight / 2)));
        }
    }
}
```

This method performs a series of calculations to plot the points for a rather complex graph. (The actual calculation is unimportant; it just generates a graph that looks attractive.) As it calculates each point, it calls the plotXY method to set the appropriate bytes in the data array that correspond to these points. The points for the graph are reflected around the x-axis, so the plotXY method is called twice for each calculation: once for the positive value of the x-coordinate, and once for the negative value.

# 7. Examine the plotXY method:

```
private void plotXY(byte[] data, int x, int y)
{
    int pixelIndex = (x + y * pixelWidth) * bytesPerPixel;
    data[pixelIndex] = blueValue;
    data[pixelIndex + 1] = greenValue;
    data[pixelIndex + 2] = redValue;
    data[pixelIndex + 3] = 0xBF;
}
```

This method sets the appropriate bytes in the data array that corresponds to x- and y-coordinates passed in as parameters. Each point plotted corresponds to a pixel, and each pixel consists of 4 bytes, as described earlier. Any pixels left unset are displayed as black. The value 0xBF for the alpha blend byte indicates that the corresponding pixel should be displayed with a moderate intensity. If you decrease this value, the pixel will become fainter. Setting the value to 0xFF (the maximum value for a byte) will display the pixel at its brightest intensity.

8. In the Visual Studio toolbar, make sure the platform is set to x64. Then, on the Debug menu, select Start Debugging to build and run the application.