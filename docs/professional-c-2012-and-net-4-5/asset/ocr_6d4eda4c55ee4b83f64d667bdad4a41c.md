into a byte array. The ReadAllText method shown earlier provides the entire contents of the specified file in a single string instance. If you are not interested in this, but instead would like to work with what comes back from the file in a line-by-line fashion, you should use the ReadAllLines method because it allows for this kind of functionality and will return a string array for you to work with.

# Writing to a File

Besides making reading from files an extremely simple process under the .NET Framework umbrella, the base class library (BCL) has made writing to files just as easy. Just as the base class library gives you the ReadAllText, ReadAllLines, and ReadAllBytes methods to read files in a few different ways, it also provides the WriteAllText, WriteAllBytes, and WriteAllLines methods to write files.

For an example of how to write to a file, use the same Windows Forms application, but use the multiline text box in the form to input data into a file. The code for the Button1_Click event handler should appear as shown here:

```
```csharp
private void button1_Click(object sender, EventArgs e)
{
    File.WriteAllText(textBox1.Text, textBox2.Text);
}
```
```

Build and start the form, type C:\Testing.txt in the first text box, type some random content in the second text box, and then click the button. Nothing will happen visually, but if you look in your root C: drive, you will see the Testing.txt file with the content you specified.

The WriteAllText method went to the specified location, created a new text file, and provided the specified contents to the file before saving and closing the file. Not bad for just one line of code!

If you run the application again, and specify the same file (Testing.txt) but with some new content, pressing the button again will cause the application to perform the same task. This time, though, the new content is not added to the previous content you specified—instead, the new content completely overrides the previous content. In fact, WriteAllText, WriteAllBytes, and WriteAllLines all override any previous files, so be very careful when using these methods.

The WriteAllText method in the previous example uses the following signature:

```
```csharp
File.WriteAllText(FilePath, Contents)
```
```

You can also specify the encoding of the new file:

```
```csharp
File.WriteAllText(FilePath, Contents, Encoding)
```
```

The WriteAllBytes method enables you to write content to a file using a byte array, and the WriteAllLines method enables you to write a string array to a file. An example of this is illustrated in the following event handler:

```
```csharp
private void button1_Click(object sender, EventArgs e)
{
string[] movies =
{
"Grease",
"Close Encounters of the Third Kind",
"The Day After Tomorrow"};
}
File.WriteAllLines(@"C:\Testing.txt", movies);
}
```
```