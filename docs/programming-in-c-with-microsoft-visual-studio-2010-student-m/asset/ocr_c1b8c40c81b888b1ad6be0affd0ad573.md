This statement causes the Python runtime to load the Shuffler.py script. The pythonScript object contains a reference to this script that you can use to invoke functions and access classes that are defined in this script.

+   b. Create another dynamic object called pythonShuffler. Call the CreateShuffler method of the pythonScript object and store the result in the pythonShuffler object.

This statement invokes the CreateShuffler function in the Python script. This function creates an instance of the Shuffler class and returns it. The pythonShuffler object then holds a reference to this object.

> Note: The pythonScript variable is a dynamic object, so Microsoft IntelliSense® does not display the CreateShuffler method (or any other methods or properties).

Your code should resemble the following code example.

```
private void ShuffleData(object[] data)
{
    // TODO: Run the script and create an instance of the Shuffler
    // class by using the CreateShuffler method in the script
    dynamic pythonScript = PythonEngine.ExecuteFile(pythonCode);
    dynamic pythonShuffler = pythonScript.CreateShuffler();
    ...
}
```

+   10. After the comment TODO: Shuffle the data, add code that calls the Shuffle method of the pythonShuffler object. Pass the data array as the parameter to the Shuffle method.

This statement runs the Shuffle method in the Python object. The DLR marshals the data array into a Python collection and then invokes the Shuffle method. When the method completes, the DLR unmarshals the shuffled collection back into the data array.

Your code should resemble the following code example.

```
private void ShuffleData(object[] data)
{
    // TODO: Shuffle the data.
    pythonShuffler.Shuffle(data);
}
```