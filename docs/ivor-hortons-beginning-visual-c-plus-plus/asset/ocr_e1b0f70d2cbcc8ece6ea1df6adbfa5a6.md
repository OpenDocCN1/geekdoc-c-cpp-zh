You then add the listener object to the collection of listeners in the Debug class:

```
Debug::Listeners->Add(listener);
```

This causes debug and trace output to be directed to Console::Out, the standard output stream.

You create an array of TraceLevel objects that represent various control levels for debug and trace output:

```
array<TraceLevel>^ levels = { TraceLevel::Off, TraceLevel::Error, TraceLevel::Warning ,TraceLevel::Verbose};
```

After creating the TraceLevel object you set the trace levels for it in a for each loop:

```
for each(TraceLevel level in levels)
{
    obj->Level = level; // Set level for messages
    Console::WriteLine(L"\nTrace level is {0}", obj->Level);
    obj->PunA();
}
```

The level is set through the Level property for obj. This sets the Level property in the TraceSwitch member, sw, which is used in the instance functions to control output.

From the output you can see that the indent you set affects output from the static WriteLine() function in both the Debug and Trace classes. You can also see how the level that you set in the TraceSwitch class member affects the output. When the value member of the TraceTest class object reaches 4, the Func() function asserts. You can rerun the example and try out the effects of the three buttons on the assertion dialog.

# Getting Trace Output in Windows Forms Applications

It's often useful to be able to output trace information from a Windows Forms application. There are a couple of barriers in the way of doing this: Firstly, the output can be voluminous, particularly if you want to trace the execution of functions that execute very frequently, such as those dealing with mouse events, and secondly and more significantly, there is no console with a Windows Forms application to receive the output. You can get around this by adding some code to the constructor of the class encapsulating the form for the application, which reassigns output for Console::Out stream to a file. I won't explain every detail of the class objects involved and how this code works at this point but I'll just offer it here as something you can plug into a Windows Forms application:

```
FileStream^ fs = gcnew FileStream(L"Trace.txt", FileMode::Create);
StreamWriter* sw = gcnew StreamWriter(fs);
sw->Autoflush = true;
Console::SetOut(sw);
```