another built-in object, it is probably the most complex object in the bunch. In addition, because the DOM serves as the liaison between web page users and *JavaScript*’s functionality, it includes the concept of *events*, which represent things that “happen” outside the explicit activity of your *JavaScript* code. Events include actions taken by a user on the current web page or even background activity performed by the web browser, such as *something* that you might have scheduled for advance or periodic execution or even incoming data over the network.

The rudimentary scratch page at *http://javascript.cs.lmu.edu/scratch* is itself a web page and, therefore, is visible as a *JavaScript* object. Type this into the scratch page and run it:

```
alert(document);
```

What do you see? You see an **alert** dialog box, of course, but what does it contain? It certainly isn’t **null** or **undefined**. Thus, at the very least, *document* is a bona fide, predefined object. The **alert** message tells you precisely that.

Because *document* is a built-in object, it must have properties. To see some of them, enter and run this script:

```
var i = 0;
for (var property in document) {
    alert(property);
    i = i + 1;
    if (i > 4) {
        break;
    }
}
```

You should see a sequence of five **alert** dialogs, each with a name such as **bgcolor**, **width**, or **getElementById**. We can’t give you a definitive list here, because different browsers may list *document*’s properties in different orders (they may even include properties that other browsers won’t have). But note how, code-wise, this is *exactly* how you would iterate through the properties of any old *JavaScript* object.

The i counter in the preceding script limits the number of properties shown to five; without it, you would have to press *Enter* or *Return* quite a number of times. There is, however, a more palatable way to view all of *document*’s properties. Try this script:

```
var footer = document.getElementById("footer");
footer.innerHTML = "<b>document properties:</b><br/>";
for (var property in document) {
    footer.innerHTML += property + "<br/>";
}
```