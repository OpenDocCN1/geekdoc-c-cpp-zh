
## Self-Check

- 6. What statement in Scriptaculous would make the element with the id of header fade out?
- 7. What must you do in your HTML code if you want initially hidden elements to appear later?
- 8. What are the two syntaxes for creating effects? Show an example of both.
- 9. How are options passed to Scriptaculous effects? How would you make the element with the id of header fade out, but take a duration of 5 seconds to do so?
- 10. Show the HTML/JavaScript code to make a sortable bulleted list of your favorite TV shows.

## Chapter Summary

- The Prototype library adds many useful features to JavaScript, such as extensions to the DOM, event-driven programming improvements, and cross-browser compatibility fixes.
- Prototype adds a lot of methods to the standard JavaScript types such as arrays, numbers, strings, and other objects.
- Prototype allows you to access elements by id with its $ function.
- Prototype can access elements' styles with its getStyle method.
- Prototype provides easier ways to traverse the DOM tree, especially its $$ function that accepts a CSS selector string parameter and returns all DOM elements that match the selector.
- Scriptaculous is a JavaScript library built on top of Prototype that allows you to add animations, drag-and-drop, and other useful effects to your pages.
- The visual effects in Scriptaculous are added as methods to each DOM element object, such as the shake and fade methods. Calling these on an element produces the effect. Each effect method can accept a set of options as a parameter, represented as an anonymous object.
- Scriptaculous implements its drag-and-drop functionality through a type called Draggable for objects that can be dragged and Droppable for targets where objects can be dropped.
- Scriptaculous allows you to rearrange the contents of lists by making the list into a Sortable object. The rearranged order can also be backed up to a server using Ajax.
- Scriptaculous allows you to create an auto-completing list that examines the text the user types and suggests longer strings that start with this text. The auto-completer can get its list of candidate strings from a server using Ajax.

## References

- Prototype home page: http://www.prototypejs.org/
- How Prototype Extends the DOM: http://www.prototypejs.org/learn/extensions
- Prototype reference chart:
  - http://www.developer.com/img/2007/01/prototype1280.png
- Scriptaculous home page: http://script.aculo.us/
- Scriptaculous wiki (API): http://wiki.github.com/madrobby/scriptaculous
- Scriptaculous tutorial: http://www.tutorialspoint.com/script.aculo.us/

## Chapter 11 Events

![](img/b9238616310716971170a44e5b96fc70_426_0.png)

### Introduction

In this chapter we'll explore more kinds of events that occur in JavaScript programs and interesting ways of handling those events. Examples of these events include mouse gestures, key presses, general page events such as loading and unloading, form submit events, and animation with timers.

- Chapter Outline
  - 11.1 Event-Handling
  - 11.1.1 The Event Object
  - 11.1.2 Mouse Events
  - 11.1.3 Keyboard and Text Events
  - 11.1.4 Form Events
  - 11.1.5 Page Events
  - 11.1.6 Timer Events
  - 11.2 Case Study: Multiplication Quiz
  - 11.2.1 Initial HTML/CSS Content
  - 11.2.2 Problems and Guesses
  - 11.2.3 Time Limits
  - 11.2.4 Final File Contents

The code shown in this chapter assumes that the reader has already learned about the Prototype JavaScript library. Prototype includes many useful additions and fixes to JavaScript and the DOM that make it much easier and more pleasant to handle events in your JavaScript programs.

### 11.1 Event-Handling

In the past couple of chapters we've seen how to handle basic mouse clicks using the click event (by attaching onclick handlers to elements), but this is just one of many events that can be handled in JavaScript. In this section we'll explore other kinds of events and write programs that handle them. Recall the way to attach an event handler to an element as shown in Example 11.1.

```
element.onevent = function;
```

### Example 11.1 Syntax template for attaching an event handler

For example, later in this chapter we'll learn about the mousemove event that occurs when the user moves the mouse over a given element. To attach an event handler named myHandler to this event for an element with an id of target, we would write:

```
$("#target").onmousemove = myHandler;
```

The event's name is similar but not quite the same as the DOM element's property for that event. For example, the click event corresponds to the onclick event property in the DOM. When you see event names in the tables in this chapter such as load or mouseup, the corresponding event property is onload or onmouseup.

Unfortunately, currently there are either missing or incomplete standards for how events should work. Therefore each organization that has built a browser has essentially invented its own event system. The systems are largely similar, but if you're doing anything complex you'll quickly bump into frustrating incompatibilities and bugs.

Prototype does a great job of repairing and standardizing events in JavaScript. In order to fully take advantage of its features, however, we must attach our event handlers in the Prototype way. If we attach our event handlers using Prototype's syntax, Prototype will do some extra work under the hood to make sure that any events that occur will be modified to work the same way on any browser.

Prototype attaches event handlers by calling an observe method on the element and passing two parameters: The event name as a string, without the "on" prefix, and the function to use as the event handler. The syntax is shown in Example 11.2.

```
element.observe("eventName", function);
```

### Example 11.2 Syntax template for attaching an event handler (Prototype)

For example, the mousemove event handler above would be attached in Prototype as follows:

```
$("target").observe("mousemove", myHandler);
```

Another nice thing about attaching event handlers the Prototype way is that you can attach more than one handler for the same event if so desired.

To maintain our sanity, we have chosen to use Prototype to help us handle events in all the examples in this section. Going through all of the various incompatibilities and how to solve them using traditional JavaScript is confusing and wastes page space, especially given that Prototype fixes most of the problems for us. If you don't want to use Prototype and want to learn how to wade through the muck yourself, see the Quirksmode pages in this chapter's References section for more information.

### 11.1.1 The Event Object

Whenever any event handler is called, it is passed a parameter representing the event that occurred. The event-handling functions we've written so far did not declare any such parameter, because we didn't need to interact with it. But if you like, you can declare this parameter in your handler and examine its state to learn more about the event that occurred. The syntax template for declaring such a handler is shown in Example 11.3.

```
function name(event) {
 statements;
}
```

### Example 11.3 Syntax template for event handler with event parameter

It may seem odd that just by declaring an event parameter you get access to information about the event. You don't even need to change anything about the code that attaches the event handler. But that's how it works in JavaScript; the parameter is optional, and if you declare it, you'll receive it and can examine it. Event objects have several properties, depending on the type of event that occurred. Every event has a type property, as shown in Table 11.1. We don't use that property very much, because usually we know what kind of event occurred simply by what function is called.

| Property Name | Type | Description |
|---|---|---|
| type | string | kind of event, such as "click" or "mousedown" |

### Table 11.1 Properties common to all event objects

(FYI, if we weren't using Prototype, Internet Explorer would not work with this model of declaring the event parameter. We'd have to access another event object called window.event instead. Thanks to Prototype we don't need to fret about such things!)

Prototype also adds several methods to enhance every event object. These methods are listed in Table 11.2. Particularly useful is the stop method, which aborts the normal behavior of an event. For example, when a mouse button is pressed or a key is typed, if we handle that event and call stop() on it, the normal click/key behavior goes away. So it is possible to make unclickable buttons or text boxes that accept only certain characters (e.g. only letters or numbers) as user input. We'll explore this in a later section of this chapter.
