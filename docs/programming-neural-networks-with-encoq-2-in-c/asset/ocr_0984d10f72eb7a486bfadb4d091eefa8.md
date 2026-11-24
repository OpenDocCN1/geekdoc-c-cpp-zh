A DataNormalization object is created that reports its progress to the current object, and has a normalization target of a CSV file. This sends the output to the CSV file specified by the target parameter.

```
DataNormalization norm = new DataNormalization();
norm.Report = this;
norm.Storage = new NormalizationStorageCSV(target);
```

Now we must create all 55 input and output fields. The input fields come from fields in the CSV file, using InputFieldCSV. The output fields are all direct copies of the input fields, using OutputFieldDirect.

```
for (int i = 0; i < 55; i++)
{
    inputField[i] = new InputFieldCSV(true, source, i);
    norm.AddInputField(inputField[i]);
    IOutputField outputField =
        new OutputFieldDirect(inputField[i]);
    norm.AddOutputField(outputField);
}
```

Next a segregator is created. It will work on a sample size of size. Only indexes, within this sample, that are between start and stop will be written to the target file.

```
IndexSampleSegregator segregator2 =
    new IndexSampleSegregator(start, stop, size);
norm.AddSegregator(segregator2);
norm.Process();
}
```

Short of segregation, no actual normalization is done by the Copy methods. The copy method is used by the Step1 method.

```
public void Step1()
{
```

Step one generates the training and evaluation files.

```
app.WriteLine(
    "Step 1: Generate training and evaluation files");
app.WriteLine(
    "Generate training file");
```