```
for (int i = 0; i < 40; i++)
{
    norm.AddOutputField(
    new OutputFieldDirect(soilType[i]));
}

if (useOneOf)
    BuildOutputOneOf(norm, coverType);
else
    BuildOutputEquilateral(norm, coverType);

norm.Process();
return norm;
}
public void Report(int total, int current,
String message)
{
    app.WriteLine(current + "/" + total + " " + message);
}
}
```

The **Copy** method is used twice by the first step. It essentially copies one CSV file to another, while segregating away some of the data. This is how the training and evaluation CSV files are created. The **Copy** method begins by accepting a source and target file. The **start**, **stop** and **size** parameters are used with an **IndexSampleSegregator**. For more information on the meaning of these three parameters, refer to the description of **IndexSampleSegregator** earlier in this chapter.

```
public void Copy(
String source,
String target,
int start,
int stop,
int size)
{
```

First we create an array of input fields to hold the 55 fields that make up the cover type CSV file downloaded earlier in this chapter.

```
IInputField[] inputField = new IInputField[55];
```