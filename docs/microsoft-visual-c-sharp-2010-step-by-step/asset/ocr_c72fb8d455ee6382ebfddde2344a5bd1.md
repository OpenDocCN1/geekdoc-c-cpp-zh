# Modify the GraphDemo application to use a Task<TResult> object

+   1. Using Visual Studio 2010, open the GraphDemo solution, located in the \\Microsoft Press\\Visual CSharp Step By Step\\Chapter 27\\GraphDemo Using Tasks that Return Results folder in your Documents folder.

This is a copy of the GraphDemo application that creates a set of four tasks that you saw in an earlier exercise.

+   2. In Solution Explorer, in the GraphDemo project, expand the GraphWindow.xaml node, and then double-click GraphWindow.xaml.cs to display the code for the form in the Code and Text Editor window.

+   3. Locate the plotButton_Click method. This is the method that runs when the user clicks the Plot Graph button on the form. Currently, it creates a set of Task objects to perform the various calculations required and generate the data for the graph, and it waits for these Task objects to complete before displaying the results in the Image control on the form.

+   4. Underneath the plotButton_Click method, add a new method called getDataForGraph. This method should take an integer parameter called dataSize and return a byte array, as shown in the following code:

```
private byte[] getDataForGraph(int dataSize)
{
}
```

You will add code to this method to generate the data for the graph in a byte array and return this array to the caller. The dataSize parameter specifies the size of the array.

+   5. Move the Statement that creates the data array from the plotButton_Click method to the getDataForGraph method as shown here in bold:

```
private byte[] getDataForGraph(int dataSize)
{
    byte[] data = new byte[dataSize];
}
```

+   6. Move the code that creates, runs, and waits for the Task objects that populate the data array from the plotButton_Click method to the getDataForGraph method, and add a return statement to the end of the method that passes the data array back to the caller. The completed code for the getDataForGraph method should look like this:

```
private byte[] getDataForGraph(int dataSize)
{
    byte[] data = new byte[dataSize];
    Task first = Task.Factory.StartNew(() => generateGraphData(data, 0, pixelWidth /
    8]);
    Task second = Task.Factory.StartNew(() => generateGraphData(data, pixelWidth / 8,
    pixelWidth / 4));
    Task third = Task.Factory.StartNew(() => generateGraphData(data, pixelWidth / 4,
```