```
}
else
{
    loggingFileWriter.WriteLine
    ("Log file status checked - Already open");
    loggingFileWriter.WriteLine("Collecting Started");
    GetMeasurements();
}
    // <summary>
    // Stops the measuring device.
    // </summary>
    public void StopCollecting()
    {
        if (controller != null)
        {
            controller.StopDevice();
            controller = null;
        }
        // New code to write to the log.
        if ((loggingFileWriter != null)
        {
            loggingFileWriter.WriteLine("Collecting Stopped");
        }
    }
    // <summary>
    // Enables access to the raw data from the device in whatever
    // units are native to the device.
    // </summary>
    // <returns>The raw data from the device in native
    // format.</returns>
    public int GetRawData()
    {
        return dataCaptured;
    }

    private void GetMeasurements()
    {
        dataCaptured = new int[10];
        System.Threading.ThreadPool.QueueUserWorkItem((dummy) =>
        {
            int x = 0;
            Random timer = new Random();
            while (controller != null)
```