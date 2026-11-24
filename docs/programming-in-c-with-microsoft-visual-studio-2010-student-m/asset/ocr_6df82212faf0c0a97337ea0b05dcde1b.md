4. Add the following code to instantiate a `DoWorkEventHandler` delegate that refers to a method called `dataCollector_DoWork`. Attach the delegate to the `DoWork` event property of the `dataCollector` member. The `dataCollector` object will call the `dataCollector_DoWork` method when the `DoWork` event is raised.

Hint: Use IntelliSense to generate a code stub for the `dataCollector_DoWork` method. To do this, type the first part of the line of code, up to the `+=` operators, and then press the TAB key twice. Visual Studio uses a built-in code snippet to complete the line of code and then add a method stub. You can do this each time you hook up an event handler to an event by using the `+=` compound assignment operator.

```
...
dataCollector.WorkerReportsProgress = true;

dataCollector_DoWork +=
    new DoWorkEventHandler(dataCollector_DoWork);
}
...
```

5. Using the same technique as in the previous step, instantiate a `ProgressChangedEventHandler` delegate that refers to a method called `dataCollector_ProgressChanged`. Attach this delegate to the `ProgressChanged` event property of the `dataCollector` member. The `dataCollector` object will call the `dataCollector_ProgressChanged` method when the `ProgressChanged` event is raised.

Your code should resemble the following code example.

```
...
dataCollector_DoWork +=
    new DoWorkEventHandler(dataCollector_DoWork);

dataCollector.ProgressChanged += new
    ProgressChangedEventHandler(dataCollector_ProgressChanged);
}
...
```

6. Add code to start the `dataCollector` BackgroundWorker object running asynchronously.

Your code should resemble the following code example.