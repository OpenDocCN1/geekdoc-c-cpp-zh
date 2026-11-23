```
alert(event.type);
		alert(event.target);
		});
	EventUtil.addHandler(document, "DOMNodeRemoved", function(event) {
		alert(event.type);
		alert(event.target);
		alert(event.relatedNode);
	});
	EventUtil.addHandler(list.firstChild, "DOMNodeRemovedFromDocument",
		function(event) {
			alert(event.type);
			alert(event.target);
		});
	list.parentNode.removeChild(list);
	});
```

This code adds event handlers for DOMSubtreeModified and DOMNodeRemoved to the document so they can handle all such events on the page. Since DOMNodeRemovedFromDocument does not bubble, its event handler is added directly to the first child of the <ul> element (which is a text node in DOM-compliant browsers). Once the event handlers are set up, the <ul> element is removed from the document.

# Node Insertion

When a node is inserted into the DOM using appendChild(), replaceChild(), or insertBefore(), the DOMNodeInserted event is fired first. The target of this event is the inserted node, and the event.relatedNode property contains a reference to the parent node. At the point that this event fires, the node has already been added to the new parent. This event bubbles, so the event can be handled at any level of the DOM.

Next, the deprecated DOMNodeInsertedIntoDocument event fires on the newly inserted node. This event doesn't bubble, so the event handler must be attached to the node before it is inserted. The target of this event is the inserted node, and the event object provides no additional information.

The last event to fire is DOMSubtreeModified, which fires on the parent node of the newly inserted node.

Considering the same HTML document used in the previous section, the following JavaScript code indicates the order of events:

```
EventUtil.addHandler(window, "load", function(event) {
	var list = document.getElementById("myList");
	var item = document.createElement("li");
	item.appendChild(document.createTextNode("Item 4"));

	EventUtil.addHandler(document, "DOMSubtreeModified", function(event) {
		alert(event.type);
		alert(event.target);
	});

	EventUtil.addHandler(document, "DOMNodeInserted", function(event) {
		alert(event.type);
	});
```