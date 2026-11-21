2. In Solution Explorer, in the GraphDemo project, double-click MainPage.xaml to display the form in the Design View window. Note the Cancel button that appears in the left pane of the form.

3. Open the MainPage.xaml.cs file in the Code and Text Editor window and locate the CancelButton_Click method. This method runs when the user selects Cancel. It is currently empty.

4. Add the following using directive to the list at the top of the file:

```
using System.Threading;
```

The types used by cooperative cancellation reside in this namespace.

5. Add a CancellationTokenSource field called tokenSource to the MainPage class and initialize it to null, as shown in the following code in bold:

```
public sealed partial class MainPage : Page
{
    ...
    private byte redValue, greenValue, blueValue;
    private CancellationTokenSource tokenSource = null;
    ...
}
```

6. Find the generateGraphData method and add a CancellationToken parameter called token to the method definition, as shown here in bold:

```
private void generateGraphData(byte[] data, int partitionStart, int partitionEnd,
    CancellationToken token)
{
    ...
}
```

7. In the generateGraphData method, at the start of the inner for loop, add the following code shown in bold to check whether cancellation has been requested. If so, return from the method; otherwise, continue calculating values and plotting the graph.

```
private void generateGraphData(byte[] data, int partitionStart, int partitionEnd,
    CancellationToken token)
{
    double a = pixelWidth / 2;
    double b = a;
    double c = pixelHeight / 2;
    for (double x = partitionStart; x < partitionEnd; x++)
    {
        double s = x * x;
        double p = Math.Sqrt(b - s);
        for (double y = -p; y < p; y += 3)
        {
            if (token.IsCancellationRequested)
            {
                token.
                return;
            }
        }
    }
}
```