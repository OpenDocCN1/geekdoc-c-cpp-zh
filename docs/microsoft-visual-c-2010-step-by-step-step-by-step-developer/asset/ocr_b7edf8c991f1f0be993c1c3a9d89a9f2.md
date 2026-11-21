```
private void doPlotBitmap()
{
 int bytesPerPixel = (graphBitmap.Format.BitsPerPixel + 7) / 8;
 int stride = bytesPerPixel * pixelWidth;
 int dataSize = stride * pixelHeight;

 Stopwatch watch = Stopwatch.StartNew();
 Task<byte[]> getDataTask = Task<byte[]>.Factory.StartNew(() =>
 getDataForGraph(dataSize));
 byte[] data = getDataTask.Result;

 duration.Content = string.Format("Duration (ms): {0}", watch.ElapsedMilliseconds);
 graphBitmap.WritePixels(new Int32Rect(0, 0, pixelWidth, pixelHeight), data,
 stride, 0);
 graphImage.Source = graphBitmap;
}
```

+   4. In the plotButton_Click method, after the if block, create an Action delegate called doPlotButtonWorkAction that references the doPlotButtonWork method, as shown here in bold:

```
private void plotButton_Click(object sender, RoutedEventArgs e)
{
 ...
 Action doPlotButtonWorkAction = new Action(doPlotButtonWork);
}
```

+   5. Call the BeginInvoke method on the doPlotButtonWorkAction delegate. The BeginInvoke method of the Action type executes the method associated with the delegate (in this case, the doPlotButtonWork method) on a new thread.

> **Note** The Action type also provides the Invoke method, which runs the delegated method on the current thread. This behavior is not what we want in this case because it blocks the user interface and prevents it from being able to respond while the method is running.

The BeginInvoke method takes parameters you can use to arrange notification when the method finishes, as well as any data to pass to the delegated method. In this example, you do not need to be notified when the method completes and the method does not take any parameters, so specify a null value for these parameters as shown in bold here:

```
private void plotButton_Click(object sender, RoutedEventArgs e)
{
 ...
 Action doPlotButtonWorkAction = new Action(doPlotButtonWork);
 doPlotButtonWorkAction.BeginInvoke(null, null);
}
```