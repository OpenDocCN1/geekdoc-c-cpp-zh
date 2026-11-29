
Take a look around the source, and note what looks familiar and what doesn't. By the end of this Ajax introduction, you should have an overall picture of how the whole thing works.

## 5.3.2 The Secret Ingredient: XMLHttpRequest

The central characteristic of an Ajax-style web page (er, *application*) is that it can send and receive new information *without* shifting from one web location to another. Dynamic HTML processes user activity and interprets it into new information to be sent back to a server on the Internet. This information, once sent, typically elicits a response from that server, usually consisting of new or updated information that must now be displayed back to the user. At this point, dynamic HTML takes over again, as the information from the server is fed back into the DOM, resulting in updates to the web page's content.

There is one catch to this connectivity: For security purposes, an Ajax application may retrieve information *only* from the same server that hosted the original Ajax web page. For example, the Ajax code in this text, which you have reached via http://javascript.cs.lmu.edu, can make network connections to only http://javascript.cs.lmu.edu. This restriction is called a *sandbox security model*—it is meant to protect you from getting web pages that make all kinds of connections to any arbitrary machine on the Internet . . . behavior that, more often than not, may be quite malicious, while putting the blame squarely on your computer!

With this caveat in mind, let's move on to some actual code. What's the new ingredient that adds Ajax to dynamic HTML? Not surprisingly, it's "just another" built-in JavaScript object: XMLHttpRequest. A web browser is Ajax capable if its JavaScript environment includes XMLHttpRequest. A quick web search should give you an up-to-the-minute list of these browsers, although at this point, unless you're running some really old software (in computer years, not human years), you can be quite confident that your browser—and your target users' browsers—will have XMLHttpRequest.

Using XMLHttpRequest is easy; it's figuring out *when* to use it that's trickier (more on that issue later). In fact, you can create and invoke an XMLHttpRequest in the usual place—a JavaScript scratch page. Type this script into our "enhanced" version at http://javascript.cs.lmu.edu/playground, or skip the typing by going right to http://javascript.cs.lmu.edu/playground/ajax:

```javascript
// Set up some objects that everyone will want to see.
var xmlHttp;
var status = document.getElementById("status");

/*
 * This function handles changes to a request's state.
 */
var stateChanged = function() {
    var state = xmlHttp.readyState;
    switch (state) {
        case 0: status.innerHTML += "Not initialized."; break;
        case 1: status.innerHTML += "Setup"; break;
        case 2: status.innerHTML += "...Sent"; break;
        case 3: status.innerHTML += "...In Process"; break;
        case 4: status.innerHTML += "...Complete";
            // Deal with the data here.
            break;
    }
};

// This is the main script sequence.
status.innerHTML = "";
if (XMLHttpRequest) {
    xmlHttp = new XMLHttpRequest();
    xmlHttp.onreadystatechange = stateChanged;

    // We expect a URL in Input 1.
    xmlHttp.open("GET", document.getElementById("input1").value, true);
    xmlHttp.send(null);
} else {
    status.innerHTML = "Sorry, no AJAX!";
}
```

To see this script in action, type any URL that starts with http://javascript.cs.lmu.edu (because this is the site that served up the page) into the *Input 1* text field, click *Run*, and watch the green status area. What happens? You should see text that gradually builds up into something like this:

*Setup...Sent...In Process...In Process...In Process...Complete*

You have just sent out your first Ajax-style HTTP request! Let’s break the script down to see what happened.

The script starts by declaring variables for the two objects that we’ll need later: the XMLHttpRequest and the status area on the web page. Assignment of the status variable is just for the sake of brevity (we don’t want to write `document.getElementById("status")` over and over again), but we definitely need to hold on to the XMLHttpRequest. After the variables comes the function *stateChanged*, followed by the main sequence.

After blanking out the status area, the script starts with this line:

```
if (XMLHttpRequest) {
```

For current browser versions, this line is a simple, elegant check for Ajax readiness—we simply test for the presence of the built-in XMLHttpRequest object. If XMLHttpRequest is defined, then the if condition evaluates to true, and we go on with our Ajax activity; otherwise, it evaluates to false, and the web page should handle the absence of Ajax in some graceful manner. In our example, the web page warns the user that Ajax is not available via the green status region.[^4]

[^4]: If you wish to support older browsers that are Ajax ready but use different request mechanisms, this line explodes into a near-page-long function. For brevity’s sake and because older browsers will eventually fall into disuse anyway, we’re leaving this inclusive but much longer version for you to find on your own. One day this check might not even be necessary, as it may become fair to assume that all current browsers will be Ajax capable.

Once we know that we can “do” Ajax, the script goes ahead and creates a new object based on the XMLHttpRequest prototype. The remainder of that if block assigns one property and calls two functions. We’ll look at the functions first:

- **open**: This function defines the connection that the XMLHttpRequest object is to make. The first argument is the method to be used for the connection (common ones are “GET”, “PUT”, and “POST”, but there are more); the second argument is the URL to access; and the third argument states whether the connection is to be asynchronous (i.e., whether to wait for it to finish before moving on). The sample script uses the “GET” method, takes whatever you typed into the Input 1 field before running the script as the URL, and says true. Of course, we want an asynchronous connection: That’s the first “A” in Ajax, after all.
- **send**: This function actually initiates the connection and may include some content (its lone argument) if applicable. In the case of the sample script, we send the request with no additional information.

After `xmlHttp.send(null);`, the script “ends”—there is no other code to run. Seem strange? At first glance, perhaps, but don’t forget that we skipped over this line:

```
xmlHttp.onreadystatechange = stateChanged;
```

This assignment, from a big-picture, structural perspective, is perhaps the most important part of the script. The onreadystatechange property is supposed to hold the JavaScript function that is to be invoked when something happens to the XMLHttpRequest object. You won’t call this function in your own script, but the browser will. And does.

Sound familiar? Déjà vu? Mais oui!—onreadystatechange is an event. While it isn't associated with a component on the web page, the way events like onclick, onblur, and onkeyup are, onreadystatechange behaves in the same way: by setting this property, you're “setting up” the XMLHttpRequest with some code to invoke when something happens, then leaving it at that until, somewhere outside your code, the environment detects “something” happening and calls the assigned function. Thus, XMLHttpRequest is event-driven, just like dynamic HTML, and notification of XMLHttpRequest changes can trigger the event handler anytime after the function is assigned, just as with those unpredictable user mouse and key events.

At this point, we can finally look at the stateChanged function, which we now know to be the event handler for whenever the “ready state” of the XMLHttpRequest changes. In fact, readyState is one more property of XMLHttpRequest, as can be seen in the body of stateChanged. In this sample script, stateChanged simply displays the current value of readyState on the page’s status component. You might recall the switch statement from Section 2.4.3. In this example, readyState can take on values from 0 to 4, with each value corresponding pretty much to the text shown in the script. We cumulatively build the innerHTML of the status area here, to show how an XMLHttpRequest’s state progresses through its connection.

As written in this example, we never see the “not initialized” state because no event triggers stateChanged if the XMLHttpRequest weren’t initialized yet. The state changes to “setup” once open is called (try the script without the send() line). We may then get more than one stateChanged invocation with readyState at “in process.” When the content at the URL has been fully loaded, the state becomes “complete.”

You may get multiple “in process” state change events, even though the state didn’t change, because “in process” is the state during which an XMLHttpRequest is receiving data from the URL’s server. Because the incoming data may be substantial, a good XMLHttpRequest implementation should keep you posted in case there are some data in the pipeline and your web page application might want to do something with them.

That about covers the entire sample script, as it was given. If you understand the script, you generally understand XMLHttpRequest. Once the request object does its work, and it settles into readyState === 4 (i.e., “completed,” “loaded,” “finished”), XMLHttpRequest’s involvement technically ends. But from an Ajax perspective, there’s one more thing to do, and that is ...

## 5.3.3 Processing Responses

You can round out the introductory Ajax script given in Section 5.3.2 by adding a line between the // Deal with the data. comment and the
