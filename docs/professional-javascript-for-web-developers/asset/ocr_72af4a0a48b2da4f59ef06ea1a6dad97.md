These various ways of reading in a file allow for maximum flexibility in dealing with the file data. For instance, you may wish to read an image as a data URL in order to display it back to the user, or you may wish to read a file as text in order to parse it.

Since the read happens asynchronously, there are several events published by each FileReader. The three most useful are progress, error, and load, which indicate when more data is available, when an error occurred, and when the file is fully read, respectively.

The progress event fires roughly every 50ms and has the same information available as the XHR progress event: lengthComputable, loaded, and total. Additionally, the FileReader's result property is available during the progress event though it may not contain all of the data yet.

The error event fires if the file cannot be read for some reason. When the error event fires, the error property of the FileReader is filled in. This object has a single property, code, which is an error code of 1 (file not found), 2 (security error), 3 (read was aborted), 4 (file isn't readable), or 5 (encoding error).

The load event fires when the file has been successfully loaded; it will not fire if the error event has fired. Here's an example using all three events:

![](bbox=[0.11, 0.41, 0.16, 0.46])

```
```javascript
var fileList = document.getElementById("files-list");
EventUtil.addHandler(fileList, "change", function(event){
    var i = 0,
    output = document.getElementById("output"),
    progress = document.getElementById("progress"),
    files = EventUtil.getTarget(event).files,
    type = "default",
    reader = new FileReader();

    if (/image/.test(files[0].type)) {
        reader.readAsDataURL(files[0]);
    } else {
        reader.readAsText(files[0]);
        type = "text";
    }

    reader.onerror = function(){
        output.innerHTML = "Could not read file, error code is " +
            reader.error.code;
    };

    reader.onprogress = function(event){
        if (event.lengthComputable){
            progress.innerHTML = event.loaded + "/" + event.total;
        }
    };

    reader.onload = function(){
        var html = "";

        switch(type){
            case "image":
                html = '<img src="' + reader.result + '"/>';;
                break;
        }
    }
});
```
```