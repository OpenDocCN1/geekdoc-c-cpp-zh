# # Working with Local Files

Until HTML5, working with files in the client browser had minimal attention and support. Typically, the breadth of functionality has consisted of simple file selection for posting to a web server. With HTML5 and a supplemental API set, the File API, we now have an increased set of functionality and more importantly a standardized set of functionality to get basic attributes of files and read different file types into the client browser through JavaScript. In this chapter, you will learn about the new set of functionality with the File API through recipes that will cover the basics as well as some newer File API specifications that are on the horizon.

# ## File API Overview

The File API provides a standardized way to interact with user-selected files in the client browser. The interfaces of the File API can be broken into three functional areas:

+   - Selecting a file or files in the FileList interface
+   - Retrieving attributes about the files through the File interface
+   - Reading the actual file through the FileReader interface

The FileList interface is a list of files selected by the user and may be traversed like an array. The File interface provides properties on the selected file. With these two interfaces, scripts can loop through selected files and retrieve key properties on the files as follows:

+   - name: The name of the file
+   - type: The type of the file in MIME format and ASCII encoded
+   - size: The size of the file in bytes
+   - lastModifiedDate: The date and time that the file was last modified