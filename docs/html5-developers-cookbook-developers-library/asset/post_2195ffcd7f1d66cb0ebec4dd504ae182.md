
3. Add the displayFiles function to loop through the files selected and display the attributes in the table.

4. Add the clearTable function and the addEventListener load trigger.

## Listing 14.2 Looping Through Multiple Files with FileList

```html
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8" />
<title>14.2 Processing Multiple Files with FileList</title>
<style>
#dropZone {
    width:300px;
    border: 2px dashed #bbb;
    -moz-border-radius: 5px;
    -webkit-border-radius: 5px;
    border-radius: 5px;
    border-style: dotted;
    padding: 25px;
    text-align: center;
    font: 20pt bold;
    color: #bbb;
}
#fileTable {
    border: 1px solid #000;
    -moz-border-radius: 5px;
    -webkit-border-radius: 5px;
    border-radius: 5px;
    padding: 5px;
    visibility:hidden;
}
tr:nth-child(odd) { background-color:#eee; }
tr:nth-child(even) { background-color:#fff; }
</style>
<script>
// initialize our drop zone
function init() {
    // Setup the drop zone and listeners.
    dropzone = document.getElementById('dropZone');
    dropzone.addEventListener('dragover', handleDragOver, false);
    dropzone.addEventListener('drop', handleFileDrop, false);
}

// handle files dropped
function handleFileDrop(evt) {
    // stop our drag and drop
    evt.stopPropagation();
    evt.preventDefault();

    // retrieve the filelist
    var files = evt.dataTransfer.files;

    // display the filelist selected
    displayFiles(files);
}

// handle files dragged over
function handleDragOver(evt) {
    // turn off drop zone while over
    evt.stopPropagation();
    evt.preventDefault();
}

// display the files selected
function displayFiles(files) {
    // clear the current table
    clearTable();

    // display number of files selected
    var fileCount = document.getElementById("fileCount");
    fileCount.innerHTML = files.length + " File(s) Selected";

    // set up fields for table generation
    var fileTable = document.getElementById("fileTable");

    if (files.length > 0) {
        var row;
        var cell;
        var textNode;

        // loop through filelist and create rows
        for (var i = 0; i < files.length; i++) {
            // add our row
            var row = fileTable.insertRow(i);

            // add the file name cell
            cell = row.insertCell(0);
            textNode = document.createTextNode(files[i].name);
            cell.appendChild(textNode);

            // add the type of file cell
            cell = row.insertCell(1);
            textNode = document.createTextNode(files[i].type);
            cell.appendChild(textNode);

            // add the file size cell
            cell = row.insertCell(2);
            textNode = document.createTextNode((files[i].size / 1024).toFixed(2) + ' KB');
            cell.appendChild(textNode);

            if (files[i].lastModifiedDate !== undefined) {
                // add the file last modified date cell
                cell = row.insertCell(3);
                textNode = document.createTextNode(files[i].lastModifiedDate);
                cell.appendChild(textNode);
            }
        }
        fileTable.style.visibility = 'visible';
    } else {
        fileTable.style.visibility = 'hidden';
    }
}

// clear the table
function clearTable() {
    // get our table
    var fileTable = document.getElementById('fileTable');
    // loop through and remove the present rows
    while (fileTable.rows.length > 0) {
        fileTable.deleteRow(fileTable.rows.length - 1);
    }
}

// initialize our window
window.addEventListener('load', init, false);
</script>
</head>
<body>
<h1>Drag multiple files to the drop zone below:</h1>
<section id="fileselection">
    <!--
    Multiple file section can also be done with the multiple attribute
    <input type="file" id="input" multiple="true"
    onchange="displayFiles(this.files)">
    -->
    <div id="dropZone">Drop files here...</div>
</section>
<section id="filesSelected">
<br>
<div id="fileCount"></div>
<table id="fileTable"></table>
</section>
</body>
</html>
```

After the page is loaded in the browser, the drop zone is initialized through the init function called by the window load event listener. The init sets the dropzone variable to the dropzone div and registers two event listeners for the dragover and drop events. When the dragover event is triggered, the handleDragOver function will be called, while the handleFileDrop function will be called with the drop event. When the files are dropped on the drop zone and the handleFileDrop is called, the script will retrieve the FileList and pass it to the displayFiles method. The displayFiles function calls the helper clearTable to clear out any past results. The clearTable removes the rows from the table until all are removed. Next, the displayFiles checks the length of the FileList to verify that files were dropped onto the drop zone. The script loops through the FileList using an index to get each File interface. With each File object, the attributes are retrieved and added as a new cell in the new row to the table. Finally, the script displays the table by making it visible, as shown in the sample output in Figure 14.1. With the use of the drop zone and the FileList sequence, HTML5 makes it easy for visitors to submit files to the client page. Up to this point, however, you have looked at the attributes of a file and not the data in the file. In the rest of the chapter, you will learn about reading different types of files in the client JavaScript.

## Drag multiple files to the drop zone below:

![](img/cb29a75fb3c38f9caf4e6aa4d9216b2c_396_0.png)

| 4 File(s) Selected | | | |
|---|---|---|---|
| contacts.xml | text/xml | 531.01KB | Thu Feb 26 2009 14:13:14 GMT-0500 (EST) |
| contacts.xls | application/vnd.ms-excel | 767.90KB | Thu Feb 26 2009 14:13:13 GMT-0500 (EST) |
| DSC_4269.JPG | image/jpeg | 3185.01KB | Fri Sep 18 2009 15:20:06 GMT-0400 (EDT) |
| good_code.png | image/png | 38.18KB | Sun Mar 06 2011 43:32 GMT-0500 (EST) |

Figure 14.1 Sample output showing multiple attributes from files dragged and dropped onto the page

## Tip

The type attribute of the File interface that is inherited from the Blob interface returns the Multipurpose Internet Mail Extensions (MIME) type of the file. The MIME type is a DOMString in all lowercase and ASCII encoded. This MIME type string can be used to filter based on file types such as image or like. As shown in Figure 14.1, there are two images of different types, but the MIME starts with image, so you can easily validate that both files are images. The MIME type provides a simple and effective way to perform file filtering and verification, as you will see in the next section.

## The FileReader Interface

To read files into client memory, the HTML5 File API specification provides a new interface called FileReader. This interface provides methods, attributes, and events that allow developers to asynchronously read files from client-side JavaScript. Through the FileReader events, you can display or process the data of the files. Several different types of files can be read because the FileReader interface has four different read methods depending on the type of file you may be reading:

- readAsArrayBuffer(Blob): Returns the file contents as an ArrayBuffer
- readAsBinaryString(Blob): Returns the file contents as a binary string
- readAsText(Blob [, encoding]): Returns the file contents as a text DOMString
- readAsDataURL(Blob): Returns the file contents as a DOMString that is a data URL

Since the FileReader interface is asynchronous, this allows for the main thread of the page to continue processing, while events are used to catch key stages of the file being read. Table 14.2 shows the events that are defined as part of the FileReader interface.

## Table 14.2 The FileReader Events

| Event Name | Attribute | Purpose |
|---|---|---|
| loadstart | onloadstart | Triggered when the read of the file begins |
| progress | onprogress | Triggered during the read of the file at the will of the browser |
| abort | onabort | Triggered when an abort action is performed |
| error | onerror | Triggered when an error is encountered during the file read |
| load | onload | Triggered when the file has been successfully read |
| loadend | onloadend | Triggered when the file read has completed, either in success or in failure |
