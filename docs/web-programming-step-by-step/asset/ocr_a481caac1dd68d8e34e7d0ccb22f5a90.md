When the page loads, we must fetch the initial question XML using Ajax. In a window.onload handler we'll create a Prototype Ajax.Request that fetches animalgame.php with a parameter of nodeid whose value is 1, since ID #1 represents the root of the question tree. We'll follow our usual Ajax template, specifying the request's onSuccess, onFailure, and onException properties. We'll specify a function named displayQuestion (as yet unwritten) to run if the Ajax data comes back successfully. If anything goes wrong, it will run our standard ajaxFailed function from earlier in this chapter. (not repeated here.) Example 12.43 shows the code.

```
window.onload = function() {
  // initialize the game at the first node of data
  new Ajax.Request("/animalgame.php",
  {
    method: "get",
    parameters: { nodeid: 1 },
    onSuccess: displayQuestion,
    onFailure: ajaxFailed,
    onException: ajaxFailed
  });
};
```

# Example 12.43 Page loading code to fetch root question XML

Now let's write the displayQuestion function. Recall that the data sent back from animalgame.php has the following format, as shown in Example 12.39:

```
<node id="1">
<question>Can it fly?</question>
<yes nodeid="13" />
<no nodeid="5" />
</node>
```

For now, all we care about is the content of the XML question element. So in our displayQuestion function, we'll ask the Ajax object's responseXML property to give us the first element with a tag of question. We do this by calling getElementsByTagName with a parameter of "question", which returns an array of matching elements, and then accessing element [0] of this array. We want the text inside that question element, so we ask for its .firstChild.nodeValue. We place this node value into the page as the innerHTML of the paragraph with the id of question. Example 12.44 shows the complete code.

```
// Parses the XML for the question and yes/no answers.
function displayQuestion(ajax) {
  var question = ajax.responseXML.getElementsByTagName("question")[0];
  var questionText = question.firstChild.nodeValue;
  $("question").innerHTML = questionText;
}
```

# Example 12.44 Code to display question XML

Figure 12.9 shows the new initial appearance of the page, which now displays the initial question.