
```
// handle any abort of the filereader reading
function onAbortHandler(evt) {
    alert('File read cancelled');
}

// handle any error with the filereader
function onErrorHandler(evt) {
    switch(evt.target.error.code) {
        case evt.target.error.NOT_FOUND_ERR:
            alert('File Not Found!');
            break;
        case evt.target.error.SECURITY_ERR:
            alert('File security error.');
            break;
        case evt.target.error.ABORT_ERR:
            break;
        case evt.target.error.NOT_READABLE_ERR:
            alert('File is not readable.');
            break;
        case evt.target.error.ENCODING_ERR:
            alert('File encoding error.');
            break;
        default:
            alert('An error occurred reading the file.');
    }
}
```

```
// initialize our window
window.addEventListener('load',init,false);
```

```
</script>
<head>
<h1>Select a csv file to process.</h1>
<section>
    <input type='file' id='input' onchange='handleFile(this)' >
    <button id='btnCancel' onclick='cancelFileReader();'>Cancel Processing</button>
</section>
<hr>
<section id='fileInfo'>
    <div id='progHolder'>
        <div id='progMeter'></div>
        <div id='fileAttributes'></div>
</section>
<br>
<div id="fileoutput"></div>
</body>
</html>
```

When the page is loaded into the browser, the visitor can browse for a CSV file to read. When the file is selected, the handleFile method is called with the file passed to it. The handleFile method first checks to validate that a CSV file has been selected by matching a regular expression for the MIME type. If the file does not match the CSV MIME type, then an alert is displayed informing the user that the file is not a CSV-formatted file. If the file is a CSV-formatted file, then the code calls the readAsText method of the FileReader instance with the file passed as the parameter. This begins the read process as an asynchronous process that will trigger the appropriate events as the read progresses. To verify that the read is asynchronous, you have placed the display of the file attributes after calling the readAsText function. The attributes will be displayed right after calling the readAsText since the read is not blocking the main thread of the script.

In the init function of the script, you registered the onloadStartHandler function to be called when the onloadstart event occurs. The onloadstart event will be triggered when the FileReader begins reading the file. When this event occurs, the onloadStartHandler displays the cancel button, progress meter, and output div.

As the file is read, you update the progress meter by having the updateProgress method called when the FileReader triggers an onprogress event. The updateProgress method checks to validate that the loaded and total attributes are available by checking the attribute lengthComputable. This attribute basically states, if true, that the loaded and total attributes are available. The updateProgress will use loaded and total to calculate the percentage complete and display this value through a progress meter, which is built by setting the width of the progMeter div in the progHolder div.

If the file finishes being read by the FileReader, then the onload event will be triggered, and the function onloadHandler will be called with the results in the event passed to the method. In the method, you turn off the cancel button and mark the progress as 100 percent so that the visitor knows the file has been read into memory. Since CSV files are line-oriented, you next split the result on line breaks to create an array of lines by executing the following line:

```
var fileArr = evt.target.result.split('\n');
```

The result reference is the text file in memory. After you have split the result into the array of lines or rows of comma-separated values, the script then loops through each array element and splits the values by the comma character. As the script loops through each row, the values are added to an output string, which is displayed in the file output div when all the rows are complete, as shown in Figure 14.3.

![](img/cb29a75fb3c38f9caf4e6aa4d9216b2c_410_0.png)

Figure 14.3 Sample output showing a selected and parsed CSV file

The method used to parse the comma-separated value file in this recipe is rather simplistic; it does not handle cases such as commas that are embedded in the values, and it does not understand the difference between quoted and unquoted values. You can find more encompassing parsing methods online, but for the purpose of showing how the readAsText method works, this recipe uses a simple model.

This recipe includes the abort option through a cancel button. If the visitor clicks the cancel button while the FileReader is reading the file, then the cancelFileReader method is called, which in turn calls the abort method on the FileReader instance, TextReader. This instructs the FileReader instance to cancel the read process, removes any information already read from memory, and triggers the onabort event. In turn, the script will catch the onabort event with the onaborthandler method and display a message to the visitor, confirming the cancellation of the reading.

You will also notice that the script includes an error handler for any errors passed with the onerror event. When a read process is aborted, an error event is created, called ABORT_ERR, and the onErrorHandler method will be called with this error. The script will simply ignore this error since you take care of the abort elsewhere. However, other errors that may be encountered will be handled with an appropriate message to the user.

This recipe shows the power of using the FileReader interface for processing a CSV file on the client browser. The results of the CSV file parsing could be filtered, displayed, and packaged up for transmittal to a web server with no work on the server. The recipe includes the functionality of reading a file, aborting the process, and handling errors that may occur. This should provide a template to start processing your files in your own web pages.

## File API Extended Specifications

You are probably wondering at this point if you can navigate the system directory, create files, and write to them. Two newer specifications are being prepared based on the File API to handle these exact use cases. The first is the File API: Directories and System, and the second is the File API: Writer. These specifications have gone through several revisions and are still in flux, so they have not been implemented by many browsers. In fact, the only browser to support these extended File API objects and methods is Chrome at this time.

> **Note**
> With Chrome 12 and newer versions, the browser uses a custom version of the requestFileSystem call, webkitRequestFileSystem. The parameters for the call are the same, but you will need to conditionally use the correct call based on the Chrome version. Ideally, as the specifications solidify and more browsers support the File API specifications, the calls will again be generic and the same across the board.

There are several objects and methods in the Directories and Writer File APIs, but a couple are key to this recipe and working with the file system and files. Here are some of the more useful directories and system interfaces:

- FileSystem: Represents the file system being worked with
- Entry: Represents a generic entry in the file system
- DirectoryEntry: Represents a directory in the file system
- FileEntry: Represents a file in the file system

And here are some of the more useful file writer interfaces:

- BlobBuilder: Used for managing Blobs of data used with the file interfaces
- FileSaver: Used to monitor writing events and progress
- FileWriter: Used for writing, truncating, and appending to a file

The DirectoryEntry and FileEntry interfaces are built on the Entry interface, which has standard copy, move, and remove methods. The Directories and Writer API sets have corresponding events and a set of possible errors. In addition, the APIs provide for both asynchronous calls, for embedded use, and synchronous calls, for use with web workers. Each of the interfaces has methods and attributes, and we recommend you review the most up-to-date specifications for current information. However, Table 14.4 describes some of the methods you will be leveraging in this chapter.

The FileWriter interface also has the attributes of length and position, which can be used for positioning the location to append or write information in the file.

Multiple methods are associated with the directory and system including copying and moving, and there are file and directory attributes that you would find in a normal directory and file explorer. These methods and attributes would make it
