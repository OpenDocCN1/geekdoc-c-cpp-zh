
{
    writer.WriteLine($"{message} {i}");
    Task.Delay(500).Wait();
    }
    writer.WriteLine("end");
    }
}
```

When you run the application, the two tasks communicate and send data between the tasks.

## USING FILES AND STREAMS WITH THE WINDOWS RUNTIME

With the Windows Runtime, you implement streams with native types. Although they are implemented with native code, they look like .NET types. However, there’s a difference you need to be aware of: For streams, the Windows Runtime implements its own types in the namespace Windows.Storage.Streams. Here you can find classes such as FileInputStream, FileOutputStream, and RandomAccessStream. All these classes are based on interfaces, for example, IInputStream, IOutputStream, and IRandomAccessStream. You’ll also find the concept of readers and writers. Windows Runtime readers and writers are the types DataReader and DataWriter.

Let’s look at what’s different from the .NET streams you’ve seen so far and how .NET streams and types can map to these native types.

## Windows App Editor

Let’s create an editor starting with the Blank App (Universal Windows) Visual Studio template.

To add commands for opening and saving a file, a CommandBar with AppBarButton elements is added to the main page (code file WindowsAppEditor/MainPage.xaml):

```
<Page.BottomAppBar>
    <CommandBar IsOpen="True">
        <AppBarButton Icon="OpenFile" Label="Open" Click="{x:Bind OnOpen}" />
        <AppBarButton Icon="Save" Label="Save" Click="{x:Bind OnSave}" />
    </CommandBar>
</Page.BottomAppBar>
```

The TextBox added to the Grid will receive the contents of the file:

```
<Grid Background="{ThemeResource ApplicationPageBackgroundThemeBrush}">
    <TextBox x:Name="Text1" HorizontalTextAlignment="Left"
        AcceptsReturn="True" />
</Grid>
```

The OnOpen handler first starts the dialog where the user can select a file. Remember, you used the OpenFileDialog earlier. With Windows apps, you can use pickers. To open files, the FileOpenPicker is the preferred type. You can configure this picker to define the proposed start location for the user. You set the SuggestedStartLocation to PickerLocationId.DocumentsLibrary to open the user’s documents folder. The PickerLocationId is an enumeration that defines various special folders.

Next, the FileTypeFilter collection specifies the file types that should be listed for the user. Finally, the method PickSingleFileAsync returns the file selected from the user. To allow users to select multiple files, you can use the method PickMultipleFilesAsync instead. This method returns a StorageFile. StorageFile is defined in the namespace Windows.Storage. This class is the equivalent of the FileInfo class for opening, creating, copying, moving, and deleting files (code file WindowsAppEditor/MainPage.xaml.cs):

```
public async void OnOpen()
{
    try
    {
        var picker = new FileOpenPicker()
        {
            ViewMode = PickerViewMode.Thumbnail,
            SuggestedStartLocation = PickerLocationId.DocumentsLibrary
        };
        picker.FileTypeFilter.Add("*.txt");
        picker.FileTypeFilter.Add("*.md");

        StorageFile file = await picker.PickSingleFileAsync();
        // ...
```

Now, open the file using OpenReadAsync. This method returns a stream that implements the interface IRandomAccessStreamWithContentType, which derives from the interfaces IRandomAccessStream, IInputStream, IOutputStream, IContentProvider, and IDisposable. IRandomAccessStream allows random access to a stream with the Seek method, and it gives information about the size of a stream. IInputStream defines the method ReadAsync to read from a stream. IOutputStream is the opposite; it defines the methods WriteAsync and FlushAsync. IContentTypeProvider defines the property ContentType that gives information about the content of the file. Remember the encodings of the text? Now it would be possible to read the content of the stream invoking the method ReadAsync. However, the Windows Runtime also knows the reader’s and writer’s concepts that have already been discussed. A DataReader object reads data from the reader’s context. The DataReader type defines methods to read primitive data types such as ReadInt16, ReadInt32, and so on. ReadLine reads a line array with ReadBytes, and a string with ReadString. The ReadString method requires the number of characters to read. The string is assigned to the Text property of the TextBox control to display the content:

```
// ...
if (file != null)
{
    IRandomAccessStreamWithContentType stream = await file.OpenReadAsync();
    using (var reader = new DataReader(stream))
    {
        await reader.LoadAsync((uint)stream.Size);
        txtText.Text = reader.ReadString((uint)stream.Size);
    }
}
catch (Exception ex)
{
    var dlg = new MessageDialog(ex.Message, "Error");
    await dlg.ShowAsync();
}
```

> NOTE Like the readers and the writers of the .NET Framework, the DataReader and DataWriter manages the stream that is passed with the constructor. On disposing the reader or writer, the stream gets disposed as well. With .NET classes, to keep the underlying stream open for a longer time you can set the leaveOpen argument in the constructor. With the Windows Runtime types, you can detach the stream from the readers and writers by invoking the method DetachStream.

On saving the document, the OnSave method is invoked. First, the FileSavePicker is used to allow the user to select the document—similar to the FileOpenPicker. Next, the file is opened using OpenTransactedWriteAsync. The NTFS file system supports transactions; these are not covered from the .NET Framework but are available with the Windows Runtime. OpenTransactedWriteAsync returns a StorageStreamTransaction object that implements the interface IStorageStreamTransaction. This object itself is not a stream (although the name might lead you to believe this), but it contains a stream that you can reference with the Stream property. This property returns an IRandomAccessStream stream.

As you can create a DataReader, you can create a DataWriter to write primitive data types, including strings as in this example. The StoreAsync method finally writes the content from the buffer to the stream. The transaction needs to be committed by invoking the CommitAsync method before disposing the writer:

```
public async void OnSave()
{
    try
    {
        var picker = new FileSavePicker()
        {
            SuggestedStartLocation = PickerLocationId.DocumentsLibrary,
            SuggestedFileName = "New Document*"
        };
        picker.FileTypeChoices.Add("Plain Text", new List<string>() { ".txt" });
        StorageFile file = await picker.PickSaveFileAsync();
        if (file != null)
        {
            using (StorageStreamTransaction tx =
                await file.OpenTransactedWriteAsync())
            {
                IRandomAccessStream stream = tx.Stream;
                using (var writer = new DataWriter(stream))
                {
                    writer.WriteString(txt1.Text);
                    tx.Stream.Size = await writer.StoreAsync();
                    await tx.CommitAsync();
                }
            }
        }
    }
    catch (Exception ex)
    {
        var dlg = new MessageDialog(ex.Message, "Error");
        await dlg.ShowAsync();
    }
}
```

The DataWriter doesn't add the preamble defining the kind of Unicode file to the stream. You need to do that explicitly, as explained earlier in this chapter. The DataWriter just deals with the encoding of the file by setting the UnicodeEncoding and ByteOrder properties. The default setting is UnicodeEncoding.Utf8 and ByteOrder.BigEndian. Instead of working with the DataWriter, you can also take advantage of the features of the StreamReader and StreamWriter as well as the .NET Stream class, as shown in the next section.

## Mapping Windows Runtime Types to .NET Types

Let's start with reading the file. To convert a Windows Runtime stream to a .NET stream for reading, you can use the extension method AsStreamForRead. This method is defined in the namespace System.IO (that must be opened) in the assembly System.Runtime.WindowsRuntime. This method creates a new Stream object that manages the IInputStream. Now, you can use it as a normal .NET stream, as shown previously—for example, passing it to a StreamReader and using this reader to access the file:

```
public async void OnOpenNet()
{
    try
    {
        var picker = new FileOpenPicker()
        {
