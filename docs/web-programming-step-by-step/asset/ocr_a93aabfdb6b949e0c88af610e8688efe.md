The template in Example 12.7 represents an asynchronous Ajax request. Our previous Display Transcript example, implemented asynchronously, would use the code shown in Example 12.8.

```
// an asynchronous Ajax request
// (this code is in some onscreen control's event handler)
var ajax = new XMLHttpRequest();
ajax.onreadystatechange = function() {
    if (ajax.readyState == 4) {
        doSomethingWith(ajax.responseText);
    }
};
ajax.open("GET", "url", true);
ajax.send(null);
```

# Example 12.7 Syntax template for asynchronous Ajax request

```
// called when the Display Transcript Async button is clicked
function DisplayTranscriptClickAsync() {
    var ajax = new XMLHttpRequest();

    // attach event handler to be executed when request is done
    ajax.onreadystatechange = function() {
        if (ajax.readyState == 4) {
            var lines = ajax.responseText.split("\n");

            // convert the lines of text into DOM items in an unordered list
            var ul = document.createElement("ul");
            for (var i = 0; i < lines.length; i++) {
                var li = document.createElement("li");
                li.innerHTML = lines[i];
                ul.appendChild(li);
            }

            // place the list onto the page in the transcriparea div
            document.getElementById("transcripareaasync").appendChild(ul);
        }
    };

    ajax.open("GET", "transcript.txt", true);
    ajax.send(null);
}
```

# Example 12.8 Asynchronous Ajax request

We've used several properties and methods of the request without yet showing a proper reference. Table 12.1 and Table 12.2 list the properties and methods of the XMLHttpRequest object.