Note: When including file paths in code, you should prefix the string with the @ symbol. This symbol instructs the C# compiler to treat any \ characters as literals rather than escape characters.

+   c. Set the DefaultExt property of openFileDlg to ".txt".

+   d. Set the Filter property of openFileDlg to "Text Documents (.txt)|*.txt".

Your code should resemble the following code example.

```
... string fname = string.Empty;
OpenFileDialog openFileDlg = new OpenFileDialog();
openFileDlg.InitialDirectory =
    @"E:\LabFiles\Lab 5\Ex1\Starter";
openFileDlg.DefaultExt = ".txt";
openFileDlg.Filter = "Text Documents (.txt)|*.txt";
}...
```

+   8. Add code to perform the following tasks:

+   a. Call the ShowDialog method of openFileDlg, and then save the result.

Note: The value that ShowDialog returns is a nullable Boolean value, so save the result in a nullable Boolean variable.

+   b. If the result is true, assign the value of the FileName property of openFileDlg to the fname variable.

Your code should resemble the following code example.

```
... bool? result = openFileDlg.ShowDialog();
if (result == true)
{
    fname = openFileDlg.FileName;
}...
```