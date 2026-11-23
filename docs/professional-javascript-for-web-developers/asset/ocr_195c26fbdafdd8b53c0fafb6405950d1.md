> Event though `focus` and `blur` don't bubble, they can be listened for during the capturing phase. Peter-Paul Koch has an excellent write-up on this topic at www.quirksmode.org/blog/archives/2008/04/delegating_the.html.

# Mouse and Wheel Events

Mouse events are the most commonly used group of events on the Web, because the mouse is the primary navigation device used. There are nine mouse events defined in DOM Level 3 Events. They are as follows:

+   - `click` — Fires when the user clicks the primary mouse button (typically the left button) or when the user presses the Enter key. This is an important fact for accessibility purposes, because `onclick` event handlers can be executed using the keyboard and the mouse.
+   - `dblclick` — Fires when the user double-clicks the primary mouse button (typically the left button). This event was not defined in DOM Level 2 Events but is well-supported and so was standardized in DOM Level 3 Events.
+   - `mousedown` — Fires when the user pushes any mouse button down. This event cannot be fired via the keyboard.
+   - `mouseenter` — Fires when the mouse cursor is outside of an element and then the user first moves it inside the boundaries of the element. This event does not bubble and does not fire when the cursor moves over descendant elements. The `mouseenter` event was not defined in DOM Level 2 Events but was added in DOM Level 3 Events. Internet Explorer, Firefox 9+, and Opera support this event.
+   - `mouseleave` — Fires when the mouse cursor is over an element and then the user moves it outside of that element’s boundaries. This event does not bubble and does not fire when the cursor moves over descendant elements. The `mouseleave` event was not defined in DOM Level 2 Events but was added in DOM Level 3 Events. Internet Explorer, Firefox 9+, and Opera support this event.
+   - `mousemove` — Fires repeatedly as the cursor is being moved around an element. This event cannot be fired via the keyboard.
+   - `mouseout` — Fires when the mouse cursor is over an element and then the user moves it over another element. The element moved to may be outside of the bounds of the original element or a child of the original element. This event cannot be fired via the keyboard.
+   - `mouseover` — Fires when the mouse cursor is outside of an element and then the user first moves it inside the boundaries of the element. This event cannot be fired via the keyboard.
+   - `mouseup` — Fires when the user releases a mouse button. This event cannot be fired via the keyboard.

All elements on a page support mouse events. All mouse events bubble except `mouseenter` and `mouseleave`, and they can all be canceled, which affects the default behavior of the browser.