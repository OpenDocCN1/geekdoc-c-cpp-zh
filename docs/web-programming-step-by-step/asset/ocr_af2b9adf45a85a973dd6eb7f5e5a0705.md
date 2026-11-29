```
// Fetches the next node of the game using Ajax.
function getNode(id) {
    new Ajax.Request("/animalgame.php",
    {
        method: "get",
        parameters: { nodeid: id },
        onSuccess: displayQuestion,
        onFailure: ajaxFailed,
        onException: ajaxFailed
    });
}
```

```
// Called when 'Yes' is clicked; requests next node and updates page.
function yesClick() {
    if (answerGiven) {
        $("question").innerHTML = "Yay, I won!";
        endGame(); // computer guessed an answer, and "Yes" it was correct
    } else {
        getNode(yesID);
    }
}
```

```
// Called when 'No' is clicked; requests next node and updates page.
function noClick() {
    if (answerGiven) {
        $("question").innerHTML = "Aww, I lost. :-(";
        endGame(); // computer guessed an answer, and "No" it was not correct
    } else {
        getNode(noID);
    }
}
```

```
// Parses the XML for the question and yes/no answers.
function displayQuestion(ajax) {
    var question = ajax.responseXML.getElementsByTagName("question")[0];
    if (question) { // XML represents a question and its yes/no response
        var yesNode = ajax.responseXML.getElementsByTagName("yes")[0];
        var noNode = ajax.responseXML.getElementsByTagName("no")[0];
        var questionText = question.firstChild.nodeValue;
        $("question").innerHTML = questionText;
        yesID = yesNode.getAttribute("nodeid");
        noID = noNode.getAttribute("nodeid");
    } else { // XML represents an answer to guess
        var answerNode = ajax.responseXML.getElementsByTagName("answer")[0];
        var answerText = answerNode.firstChild.nodeValue;
        $("question").innerHTML = "Is your animal: " + answerText + "?";
        answerGiven = true;
    }
}
```

# Example 12.53 Final contents of animalgame.js