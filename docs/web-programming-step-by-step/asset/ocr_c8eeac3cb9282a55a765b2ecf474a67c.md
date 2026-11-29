"truthy" value (an actual defined object), the if test will pass. But if question is undefined, the test will fail and the code will execute its else branch. Example 12.47 shows partial code.

```
// Parses the XML for the question and yes/no answers.
function displayQuestion(ajax) {
    var question = ajax.responseXML.getElementsByTagName("question")[0];
    if (question) {
        // this XML represents a question and its yes/no response.
        var yesNode = ajax.responseXML.getElementsByTagName("yes")[0];
        var noNode = ajax.responseXML.getElementsByTagName("no")[0];
        var questionText = question.firstChild.nodeValue;
        $("question").innerHTML = questionText;

        yesID = yesNode.getAttribute("nodeid");
        noID = noNode.getAttribute("nodeid");
    } else {
        // this XML represents an answer to guess
    }
}
```

# Example 12.47 Code to display a question or answer from XML

Now let's consider what code should be run in the else branch to handle answer XML responses. Instead of getting the first element with tag name question, we should get the first element with tag name answer. The text inside this node should be displayed on the page, but not by itself as questions are. Since the text will be an animal name like "horse" or "elephant", we should surround it with a few words so that the page will ask the user if this is the correct animal, such as, "Is your animal horse?" Example 12.48 shows the code that should go in the else branch in place of ... above.

```
} else {
    // this XML represents an answer to guess
    var answerNode = ajax.responseXML.getElementsByTagName("answer")[0];
    var answerText = answerNode.firstChild.nodeValue;
    $("question").innerHTML = "Is your animal: " + answerText + "?";
}
```

# The Animal Game

Think of an animal, then let me guess it!

![](bbox=[0.22, 0.74, 0.73, 0.89])

# Example 12.48 Code to display an answer from XML