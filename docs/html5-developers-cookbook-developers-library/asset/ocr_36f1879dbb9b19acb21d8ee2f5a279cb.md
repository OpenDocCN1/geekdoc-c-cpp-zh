FileList interface by checking for the presence of the Files array, a message is displayed in the fileAttributes section, but you could handle this by continuing with your logic or asking the visitor for more information.

If the FileList interface is supported, you grab a specific instance from the array of files, a File, by referencing the first file in the Files array, fileList.files[0]. You then use that file interface instance to get the name, type, size, and lastModifiedDate properties. A conversion is performed on the size attribute since the unit of measure is in bytes and it is more common to see file sizes referenced in kilobytes. The equation converts the bytes into kilobytes. You could enhance this by having a function take the bytes and show the conversion in kilobytes, megabytes, or another unit based on the total number of bytes as is done in normal directory listings.

> Note
> The FileList interface inherits from a Blob, so it includes the size and type attributes. With the File interface, the name and lastModifiedDate attributes are added. However, in several browser platforms, the lastModifiedDate is not available and will return an undefined value when asked for.

In this recipe, you took a file that the visitor selected and showed the file's attributes. This can be convenient for filtering files prior to uploading to servers or just showing a confirmation to the user. The next recipe will expand on this and provide an interface for the visitor to select multiple files to be processed.

# BEGINNER RECIPE:
Processing Multiple Files with Drag and Drop

The FileList interface provides the capability to handle an array of File objects from the local file system. This recipe shows how a drag-and-drop area can be used with the FileList to handle multiple files selected by the user. This can have several different uses, including the filtering of files by name, size, or type, and confirmation by the user of the files they selected. Once the files are dragged and dropped onto the drop zone, the script will loop through the FileList sequence using the length property. The length property returns the numbers of elements, or File objects in the FileList, and can be used to “walk” through the sequence of files. For each File object, the page will display the file attributes in a table to confirm to the viewer what was dropped onto the page’s drop zone. To create the drag-and-drop page, follow these steps and the code in Listing 14.2:

+   1. Create the page in Listing 14.2 with the style and body tags for the drop zone and filesSelected section. Make sure that the input element has the multiple attribute and the onchange event handler.

+   2. Add the drop zone event listeners in an init function, and add the handleFileDrop and handleDragOver functions for enabling the drop zone.