# Text Fields and Text Areas

The `<input type="text">` attribute mentioned earlier this chapter allows the user to enter only a single line of text. When you want to allow multiple lines of text in a single input item, use the `<textarea>` and `</textarea>` tags to create a text area instead of just a text field. Any text you include between these two tags is displayed as the default entry. Here's an example:

```
<textarea name="comments" rows="4" cols="20">Your message here.</textarea>
```

As you probably guessed, the rows and cols attributes control the number of rows and columns of text that fit in the input box. The cols attribute is a little less exact than rows and approximates the number of characters that fit in a row of text. Text area boxes do have a scrollbar, however, so the user can enter more text than what fits in the display area.

The text and textarea objects also have a few methods you can use:

+   - focus() sets the focus to the field. This positions the cursor in the field and makes it the current field.
+   - blur() is the opposite; it removes the focus from the field.
+   - select() selects the text in the field, just as a user can do with the mouse. All of the text is selected; there is no way to select part of the text.

You can also use event handlers to detect when the value of a text field changes. The text and textarea objects support the following event handlers:

+   - The onfocus event happens when the text field gains focus.
+   - The onblur event happens when the text field loses focus.
+   - The onchange event happens when the user changes the text in the field and then moves out of it.
+   - The onselect event happens when the user selects some or all of the text in the field. Unfortunately, there's no way to tell exactly which part of the text was selected. (If the text is selected with the select() method described previously, this event is not triggered.)

If used, these event handlers should be included in the `<input>` tag declaration. For example, the following is a text field including an onchange event that displays an alert:

```
<input type="text" name="text1" onchange="window.alert('Changed.');" />
```