
- Real-time form data validation: Form data such as user IDs, serial numbers, postal codes, or even special coupon codes that require server-side validation can be validated in a form before the user submits a form.
- Auto-completion: A specific portion of form data such as a search term, email address, name, or city name may be auto-completed as the user types.
- Load on demand: Based on a client event, a web page can fetch more data in the background, allowing the browser to load pages more quickly.
- Sophisticated user interface controls and effects: Controls such as trees, menus, data tables, rich text editors, calendars, and progress bars allow for better user interaction with web pages, generally without requiring the user to reload the page.
- Refreshing data and server push: Web pages can repeatedly request or poll a server for up-to-date data to retrieve sports scores, stock quotes, weather, application-specific data, etc. Ajax techniques can be used to get a set of data without reloading a full page. Polling is not the most efficient means of ensuring that data on a page is the most current, but it is normally the best option for web pages at the moment due to the nature of HTTP.
- Partial submit: A web page can submit form data without requiring a full page refresh.
- Mashups: A web page can obtain data using a server-side proxy or by including an external script to mix external data with your application's or your service's data. You can mix content or data from a third-party application such as Google Maps with your own page.
- Web applications: Ajax techniques can be made to create single-page marshaled applications that look and feel much like a desktop application.

## 12.1.1 History and Compatibility

The term "Ajax" was coined by Jesse James Garrett in February 2005, but the technologies that make it possible have been around for many years. Microsoft invented the object that would become today's XMLHttpRequest. The object, which was then called Microsoft.XMLHTTP, served as a way to fetch data from a web server dynamically. It was created as part of an effort to build a more interactive web version of Microsoft Outlook. Once web developers discovered the existence of this object, they began experimenting with using it for their own dynamic web sites.

Over time, a standardized version of this object was proposed to the W3C, called XMLHttpRequest. This has become a web standard that is part of every modern browser, including Firefox, Safari, Opera, and others. Ironically, one browser not to support XMLHttpRequest is Microsoft Internet Explorer 6 and prior, which still use their old Microsoft.XMLHTTP object. In Internet Explorer 7, Microsoft added XMLHttpRequest support to match the other browsers.

The fact that IE did not support XMLHttpRequest object until IE7 has made it more cumbersome to write Ajax applications. Developers who want compatibility with older versions of IE and with compliant browsers must insert checks in their code to see which object to use. Thankfully, there is not much code needed to work around this, because once the object is created, it behaves the same way whether it's a Microsoft.XMLHTTP object or the standard XMLHttpRequest object.

## Self-Check

- 1. What does the term "Ajax" stand for? Is Ajax a programming language? What language(s) and technologies are involved in Ajax?
- 2. Name three situations in which it would be useful to use Ajax on a web site.
- 3. What is the difference between synchronous and asynchronous communication between a web browser and web server? Which style does Ajax use, and why is this helpful?
- 4. Who created the technologies necessary to do Ajax? Which browsers support Ajax today?

## 12.2 Using XMLHttpRequest to Fetch Data

Since fetching data with Ajax can be complicated, we'll explain the Ajax process step-by-step. We'll begin with text data rather than complex XML data. We'll also begin with a simpler synchronous program rather than asynchronous. Each step will provide a working program that downloads and displays data using Ajax, with each version improving on previous ones. The steps will be:

- Synchronized JavaScript and text-only data (perhaps we'll call this "Sjat"?)
- Asynchronous JavaScript and text-only data (Ajat?)
- Asynchronous JavaScript and text-only data, using Prototype (Ajap?)
- Asynchronous JavaScript and XML data (true Ajax)

### 12.2.1 Synchronous Requests

Enough talk; let's write some Ajax code. Imagine that we have a web site with a text file of data. We also have a page with a button and a text area. We'd like to make it so that when the user clicks the button, the contents of the data file will be downloaded and shown inside the text area.

The basic code you need to synchronously fetch text data using XMLHttpRequest follows:

```
// this code is in some onscreen control's event handler
var ajax = new XMLHttpRequest();
ajax.open("GET", "url", false);
ajax.send(null);
```

// at this point in the code, the web request has completed
do something with ajax.responseText;

### Example 12.1 Syntax template for synchronous Ajax request

Generally you have some kind of button or control that, when clicked, causes JavaScript code like the above to execute. You create an XMLHttpRequest object and ask it to retrieve data from the URL of interest. The contents of the response (i.e., the data) are stored into a property of the request object called responseText. You can do anything you like with this text, such as put it directly onto the page or process it in other ways. For example, the short page in Example 12.2 has a Load button that, when clicked, will retrieve data from the file notes.txt and place that data inside a textarea with the ID of output.

```
<textarea id="output" rows="4" cols="40"></textarea><br />
<button id="load">Load</button>
```

```
window.onload = function() {
    document.getElementById("load").onclick = loadClick;
};
```

```
function loadClick() {
    var ajax = new XMLHttpRequest();
    ajax.open("GET", "notes.txt", false);
    ajax.send(null);
    $("output").value = ajax.responseText; // request has completed
}
```

### Example 12.2 Synchronous Ajax request

The action of fetching text from a URL is common enough that we could make a helper function for it, which would be reusable in many different situations. Example 12.3 gives such a helper function. The loadClick function could be modified to use our new helper function.

```
// Fetches the text at the given URL using XMLHttpRequest and returns it.
function downloadText(url) {
  var ajax = new XMLHttpRequest();
  ajax.open("GET", url, false);
  ajax.send(null);
  return ajax.responseText;
}

function loadClick() {
  document.getElementById("output").value = downloadText("notes.txt");
}
```

### Example 12.3 downloadText synchronous helper function

Now that we have a helper to fetch text from a URL, let's write a more complex example. Suppose you have a text file named transcript.txt that represents a transcript of a chat between two users, like the following:

```
1:57 | Jessica Miller | yeah i have been thinking about that
1:57 | Marty Stepp | in what order should the book cover various topics?
1:57 | Jessica Miller | i have been thinking about that too
...
```

### Example 12.4 Contents of transcript.txt

Imagine you want to write a page that fetches the text of this file dynamically and converts its contents into a bulleted list on the page. The code in Example 12.5 uses our new downloadText function to do exactly that.

```
<div id="transcriptarea"></div>
<button id="displaytranscript">Display Transcript</button>

// called when the Display Transcript button is clicked
function displayTranscriptClick() {
  var text = downloadText("transcript.txt"); // fetch the text
  var lines = text.split("\n");

  var ul = document.createElement("ul"); // convert lines into DOM list items
  for (var i = 0; i < lines.length; i++) {
    var li = document.createElement("li");
    li.innerHTML = lines[i];
    ul.appendChild(li);
  }

  // place the list onto the page in the transcriptarea div
  document.getElementById("transcriptarea").appendChild(ul);
}
```

### Example 12.5 Using downloadText helper
