
| Interface | Method | Purpose |
|---|---|---|
| FileSystem | requestFileSystem | Requests a file system in which to store application data |
| Entry | copyTo | Copies an Entry of either a Directory or File to a given location |
| Entry | getMetadata | Retrieves metadata about this Entry |
| Entry | getParent | Retrieves the parent DirectoryEntry of the Entry |
| Entry | moveTo | Moves an Entry from its current file system location to a different location |
| Entry | remove | Deletes the Entry, whether a file or directory |
| Entry | toURL | Returns a URL for the given Entry that can be used for reference |
| FileEntry | createWriter | Creates an instance of a file writer for writing to the file |
| FileEntry | file | Returns the file that the FileEntry is pointing to |
| FileWriter | seek | Sets the position of the location in the file for executing the next write method |
| FileWriter | truncate | Changes the length of the file either by shortening or by extending |
| FileWriter | write | Writes the data provided into the File at the current position |

fairly easy to make your own file and directory explorer. Unfortunately, we do not have the room here to create a recipe such as this, but you can find all the necessary information for using these methods and attributes in the Directories and System API specification. One thing to note, though, is that these interfaces appear to deal with a file system that is “generated” by the browser in a sandbox specific to the originating domain for security purposes. In the next recipe, you will create a file in a local file system and write some data to the file.

## ADVANCED RECIPE:

### Creating a Local File

In this recipe, you will create a page that uses a local text file to store a list of user-added email addresses. The page will allow the user to add an email address, which will be appended to the file; display the list of email addresses from the file; and remove the file.

### Note

Since there is no security permission interface for allowing a user to authorize the browser to access the local file storage at this time, you must instruct the Chrome browser that permission is given by launching the browser with two arguments: --unlimited-quota-for-files and --allow-file-access-from-files. To launch the Chrome browser with these arguments, you can launch Terminal in the Mac OS and use the following command:

```
open /Applications/Google\ Chrome.app -n --args --unlimited-quota-for-files --allow-file-access-from-files
```

This command will launch the Chrome browser, passing in the command-line arguments that instruct the browser to allow file access and set an unlimited quota for the files. If you do not launch Chrome in this manner, you will receive security or permission errors that prevent you from accessing the file system.

This script would normally use the requestFileSystem method to retrieve a reference to the local file system; however, in Chrome 12 and newer, the browser uses its own version of the method, webkitRequestFileSystem, since the specification has been in flux. In addition, conditional logic is used in the script to create a Blob object through either the BlobBuilder or the WebKitBlobBuilder depending on the browser version. To create the page, perform the following steps to create Listing 14.5:

- 1. Create a blank HTML file and add the body HTML from Listing 14.5, which includes the email input element, multiple button elements, and display div for the list of email addresses to be displayed.
- 2. Add the fileErrorHandler function, which will handle any directory or file errors that are encountered by the asynchronous code.
- 3. Add the fileAction function in the script shown in Listing 14.3, which gets the file reference and acts as a dispatcher based on the action requested by the user.
- 4. Add the writeToFile, readFromFile, and removeFile functions, which handle the specific action with the passed-in file reference.
- 5. Add the event listener for the page load, which will kick off the fileAction method to show any email addresses if the storage file exists.

### Listing 14.5 Storing a List of Emails in a Local File

```html
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8" />
<title>14.5 File Creating / Writing Async</title>
<script>
// File API error handler
function fileErrorHandler(e) {
var msg = "";

// Set the appropriate error message based on code
switch (e.code) {
case FileError.NOT_FOUND_ERR:
msg = "File or directory not found.";
break;
case FileError.SECURITY_ERR:
msg = "Security issue found.";
break;
case FileError.NOT_READABLE_ERR:
msg = "File or directory cannot be read.";
break;
case FileError.ENCODING_ERR:
msg = "Address of file or directory malformed.";
break;
case FileError.NO_MODIFICATION_ALLOWED_ERR:
msg = "File or directory cannot be modified.";
break;
case FileError.INVALID_STATE_ERR:
msg = "File or directory state error.";
break;
case FileError.SYNTAX_ERR:
msg = "Syntax error with writing to file.";
break;
case FileError.INVALID_MODIFICATION_ERR:
msg = "Modification requested is invalid.";
break;
case FileError.QUOTA_EXCEEDED_ERR:
msg = "Not enough space in storage quota remains.";
break;
case FileError.TYPE_MISMATCH_ERR:
msg = "Wrong type for file or directory.";
break;
case FileError.PATH_EXISTS_ERR:
msg = "Path already exists.";
break;
default:
msg = "Unknown file API error.";
break;
}
}

console.log('File API error: ' + msg);
}

// Function to get fileSystem and dispatch action
function fileAction(actionType) {

var fileName = 'HTML5FileText.txt';

// Begin the asynchronous process of working with the file system
// Retrieve the fileSystem object
window.webkitRequestFileSystem(window.PERSISTENT, 1024 * 1024,
function(fileSystemObj) {

// Retrieve a reference to the file or create the file if not present
fileSystemObj.root.getFile(fileName, {create:true}, function(fileEntry) {

// Dispatch to the handler function
switch (actionType) {
case 'write':
writeToFile(fileEntry);
break;
case 'read':
readFromFile(fileEntry);
break;
case 'remove':
removeFile(fileEntry);
break;
}
}, fileErrorHandler);
}, fileErrorHandler);
}

// Async handler for appending entry to file
function writeToFile(fileEntry) {

// Create a writer to the file
fileEntry.createWriter(function(fileWriter) {

// onwriteend handler for the writer
fileWriter.onwriteend = function(e) {
console.log('Write to file successful.');
readFromFile(fileEntry);
};

// onerror handler for the writer
fileWriter.onerror = function(e) {
console.log('Write to file failed: ' + e.toString());
};
});

// Create a blob for use in adding to file
var bb = new (window.BlobBuilder || window.WebKitBlobBuilder)();
var emailAdd = document.getElementById('emailaddress').value + " <br/> ";
bb.append(emailAdd);

// Seek the end of the file and then add the blob
fileWriter.seek(fileWriter.length);
fileWriter.write(bb.getBlob('text/plain'));
}, fileErrorHandler);
)

// Async handler for reading file
function readFromFile(fileEntry) {
    // Retrieve the file object
    fileEntry.file(function(file) {
        // Create a file reader
        var reader = new FileReader();
        // onloadend reader handler
        reader.onloadend = function(e) {
            // Display the file results
            var emailDiv = document.getElementById('emailList');
            emailDiv.innerHTML = this.result;
        };
        // Read the file using the reader
        reader.readAsText(file);
        fileErrorHandler();
    })
}

// Async handler for removing file
function removeFile(fileEntry) {
    // Remove the file
    fileEntry.remove(function() {
        console.log('File removed.');
    }, fileErrorHandler);
}

// Read from file by default
window.addEventListener('load', fileAction('read', false));
</script>
</head>
<body>
<input type="email" id="emailAddress" /> <button onclick="fileAction('write');">
Add Email</button>
<button onclick="fileAction('read');">Read Emails</button>
<button onclick="fileAction('remove');">Remove File</button>
<br/><br/>
<div id="emaillist"></div>
</body>
</html>
```

To launch the page created in Listing 14.5, make sure to launch Chrome via the command line with the arguments for providing permission to the local file system. If Chrome is not launched with these parameters, then the page will not be able to work with the local files. When the page loads, the page is told to load any emails from the file and display them in case the file exists currently. This is done by calling the fileAction function with the read value. In the fileAction function, you start a series of asynchronous function calls by first getting a reference to the file system via the webkitRequestFileSystem method. You pass to the function the duration of the file flag, size of the file, inline callback function, and error handler. The duration flag informs the browser how to handle the files, specifically, whether to allow the browser to remove the files if necessary (TEMPORARY) or to leave the files alone (PERSISTENT). In this example, you have created one generic error handler for all the directory and file method calls even though some of the error codes may not be applicable. The set of error codes is consistent, however, across the File APIs. You could, of course, have separate error handlers for more specialized error messages and actions based on your need.

After you have a handle to the file system, the script then executes the getFile method on the file system root object, passing in the filename, an opening parameter, success callback, and error handler. In this case, when you get the file, you inform the method to create the file if the file is not present by setting the create flag to true. If the flag were set to false, the method would not create the file if not present and would act only as an opening function. After getting the file entry, the script then dispatches the flow to the readFromFile function, which continues the asynchronous flow by getting the file and reading it via a file reader object instance. When the file reader object finishes reading the file, the results are then displayed in the result div, as shown in Figure 14.4.

Now that the file is created, the user can add email addresses by entering them and clicking the Add Email button, which will kick off the fileAction. The fileAction will launch the writeToFile where you will create a fileWriter to work with writing the text to the file. The script first sets some handlers for when the fileWriter is complete, onwriteend, and, if the writing of the text fails for any reason, onerror. The script uses the BlobBuilder to create a Blob object of the email address that was entered. In this case, you conditionally select the interface since it differs between
