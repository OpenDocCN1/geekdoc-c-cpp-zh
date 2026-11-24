```
...
dataCollector.ProgressChanged += new
ProgressChangedEventHandler(dataCollector_ProgressChanged);
dataCollector.RunWorkerAsync();
}
...
```

# Task 6: Implement the dataCollector_DoWork method

+   1. Underneath the GetMeasurements method, locate the dataCollector_DoWork method.

This method was generated during the previous task. It runs on a background thread, and its purpose is to collect and store measurement data.

+   2. In the dataCollector_DoWork method, remove the statement that raises the NotImplementedException exception and add code to perform the following actions:

+   a. Instantiate the dataCaptured array with a new integer array that contains 10 items.

+   b. Define an integer i with an initial value of zero. You will use this variable to track the current position in the dataCaptured array.

+   c. Add a while loop that runs until the dataCollector.CancellationPending property is false.

Your code should resemble the following code example.

```
...
void dataCollector_DoWork(object sender, DoWorkEventArgs e)
{
dataCaptured = new int[10];
int i = 0;
while (!(dataCollector.CancellationPending)
{
}
...
```