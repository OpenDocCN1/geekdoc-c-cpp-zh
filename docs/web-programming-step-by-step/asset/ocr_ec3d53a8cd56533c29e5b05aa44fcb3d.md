```
// Downloads the text at the given URL using XMLHttpRequest,
// then calls the given function, passing the XMLHttpRequest to it.
function downloadTextAsync(url, fn) {
var ajax = new XMLHttpRequest();

// Call the function fn if the request completes successfully,
// or show an error message if the request failed
ajax.onreadystatechange = function() {
if (ajax.readyState == 4) {
if (ajax.status == 200) {
fn(ajax); // call function fn; pass ajax as parameter to it
} else {
alert("Error fetching text of " + url + ":\n"
+ ajax.status + " " + ajax.statusText);
}
};
};

// begin the request
ajax.open("GET", url, true);
ajax.send(null);
}
```

# Example 12.9 downloadTextAsync asynchronous helper function

```
// called when the Display Transcript Async button is clicked
function displayTranscriptClickAsync() {
downloadTextAsync("transcript.txt", ajaxCompleted);
}

// event handler to be executed when request is done
function ajaxCompleted(ajax) {
var lines = ajax.responseText.split("\n");

// convert the lines of text into DOM items in an unordered list
var ul = document.createElement("ul");
for (var i = 0; i < lines.length; i++) {
var li = document.createElement("li");
li.innerHTML = lines[i];
ul.appendChild(li);
}

// place the list onto the page in the transcriptarea div
document.getElementById("transcriptareaasync").appendChild(ul);
}
```

# Example 12.10 Using downloadTextAsync helper

# 12.2.4 Prototype's Ajax Features

The Ajax we've seen so far has some drawbacks. It's clunky and not the most readable code. It refers to "magic numbers" such as a ready state of 4. And, worst of all, it doesn't work in Internet