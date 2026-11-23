The first event is pageshow, which fires whenever a page is displayed, whether from the bfcache or not. On a newly loaded page, pageshow fires after the load event; on a page in the bfcache, pageshow fires as soon as the page’s state has been completely restored. Note that even though the target of this event is document, the event handler must be attached to window. Consider the following:

```
(function(){
  var showCount = 0;
  EventUtil.addHandler(window, "load", function(){
    alert("Load fired");
  });
  EventUtil.addHandler(window, "pageshow", function(){
    showCount++;
    alert("Show has been fired " + showCount + " times.");
  });
}) );
```

This example uses a private scope to protect the showCount variable from being introduced into the global scope. When the page is first loaded, showCount has a value of 0. Every time the pageshow event fires, showCount is incremented and an alert is displayed. If you navigate away from the page containing this code and then click the Back button to restore it, you will see that the value of showCount is incremented each time. That’s because the variable state, along with the entire page state, is stored in memory and then retrieved when you navigate back to the page. If you were to click the Reload button on the browser, the value of showCount would be reset to 0 because the page would be completely reloaded.

Besides the usual properties, the event object for pageshow includes a property called persisted. This is a Boolean value that is set to true if the page is stored in the bfcache or false if the page is not. The property can be checked in the event handler as follows:

![](bbox=[0.05, 0.61, 0.1, 0.66])

```
(function(){
  var showCount = 0;
  EventUtil.addHandler(window, "load", function(){
    alert("Load fired");
  });
  EventUtil.addHandler(window, "pageshow", function(){
    showCount++;
    alert("Show has been fired " + showCount + " times. Persisted: " + event.persisted);
  });
}) );
```

PageShowEventExample01.htm

The persisted property lets you determine if a different action must be taken depending on the state of the page in the bfcache.

The pagehide event is a companion to pageshow and fires whenever a page is unloaded from the browser, firing immediately before the unload event. As with the pageshow event, pagehide fires