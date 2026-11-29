The Ajax.Request object also exposes a number of event options, also called callbacks, which can be assigned event handlers to be called when various stages of the request cycle are reached. You can attach event handler functions to these event options by passing them to the request's constructor. The most common event option to set is onSuccess, which occurs when the request completes successfully. Notice the capital S in onSuccess; unfortunately the designers of Prototype decided to break from the standard all-lowercase naming convention of events (such as onclick) and chose to camel-case their event names. Example 12.12 illustrates a complete usage of Ajax.Request:

```
// called when the Display Transcript Async button is clicked
function displayTranscriptClickAsync3() {
new Ajax.Request({
"transcript.txt",
{
method: "get",
onSuccess: ajaxCompleted
}
});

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

// place the list onto the page in the transcriparea div
$("#transcriptareaasync").appendChild(ul);
}
```

# Example 12.12 Using Ajax.Request

Notice that when Prototype calls the event handler, it passes the underlying XMLHttpRequest object, which we called ajax, as its first parameter. This allows the event handler to still be able to access the responseText and other properties from this object as before. Table 12.4 lists common event options exposed by the Ajax.Request object:

| Event Option | Occurs When... |
| :--- | :--- |
| onSuccess | the request completes successfully |
| onFailure | the request was unsuccessful |
| onComplete | the request completes, whether successful or unsuccessful |
| onException | an exception occurs during the request |
| on### | the request fails with an error code of ### (e.g. on404, on500, ...) |

Table 12.4 Event options exposed by Ajax.Request