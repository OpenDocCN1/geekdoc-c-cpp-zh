
## 9. RGtk2: Widgets Using Data Models

```
[1] "Lorem ipsum dolor sit amet ..."
```

The insert method will insert text at a specified iterator:

```
buffer$insert(bounds$start, "prefix")
```

The delete method will delete the text between two iterators. An important observation is that we always pass the actual iterator, i.e., the iter component of the list, to the above methods. Passing the original list would not work.

Next, we introduce the methods for updating an iterator. We can move an iterator forward or backward, stopping at a certain type of landmark. Supported landmarks include characters (forwardChar, forwardChars, backwardChar, and backwardChars), words (forwardWordEnd and backwardWordStart), and sentences (backwardSentenceStart and forwardSentenceEnd). There are also various methods, such as insideWord, for determining the textual context of the iterator. Example 9.11 shows how some of the above are used, in particular how these methods update the iterator rather than return a new one.

### Example 9.11: Finding the word that is clicked by the user

This example shows how we can find the iterator corresponding to a mouse click. In the callback we obtain the X and Y coordinates of the mouse-button-press event, find the corresponding iterator, and retrieve the surrounding word:

```
gSignalConnect(view, "button-press-event",
 f=function(view, event, ...) {
 start <- view$getIterAtLocation(event$getX(),
 event$getY())$iter
 end <- start$copy()
 start$backwardWordStart()
 end$forwardWordEnd()
 val <- start$getText(end)
 print(val)
 return(FALSE) # call next handler
 })
```

### Marks

A text mark tracks a position in the document that is relative to other text and is preserved across buffer modifications. We can think of a mark as an invisible object stuck between two characters. An example is the text cursor, the position of which is represented by a mark.

Marks are identified by name. We retrieve the mark for the cursor, which is called "insert":

```
insert <- buffer$getMark("insert")
```

To access the text at a mark, we need the corresponding iterator:

```
insert_iter <- buffer$getIterAtMark(insert)$iter
bounds_start$getText(insert_iter)
```

```
[1] "Lorem ipsum dolor sit amet ..."
```

Marks have a gravity of "left" or "right", with "right" being the default. If text is inserted at a mark with right gravity, then the mark is moved to the end of the insertion. A mark with left gravity would not be moved. This is intuitive if we relate it to the behavior of the text cursor, which has right gravity. For obvious reasons, the cursor always advances as the user inserts text by typing. We demonstrate this programmatically:

```
insert_iter$getOffset()
```

```
[1] 36
```

```
buffer$insert(insert_iter, "at insertion point")
buffer$getIterAtMark(insert)$iter$getOffset()
```

```
[1] 54
```

A custom mark is created with its name, gravity, and position. We create one for the start of the document:

```
mark <- buffer$createMark(mark.name = "start",
                      where = buffer$getStartIter()$iter,
                      left.gravity = TRUE)
```

If we set left.gravity to "TRUE", the iterator will not move when text is inserted.

### Tags

Tags are annotations placed on specific regions of a text buffer. To create a tag, we call the createTag method, which takes an argument for each attribute to apply to the text. Here, we create three tags: one for bold text, one for italicized text, and one for large text:

```
tag_bold <- buffer$createTag(tag.name="bold",
         weight=PangoWeight["bold"])
tag_emph <- buffer$createTag(tag.name="emph",
         style=PangoStyle["italic"])
tag_large <- buffer$createTag(tag.name="large",
         font="Serif normal 18")
```

Next, we associate the tags with one or more regions of text:

```
iter <- buffer$getBounds()
buffer$applyTag(tag_bold, iter$start, iter$end) # iters update
buffer$applyTagByName("emph", iter$start, iter$end)
```

### Selection and the clipboard

The selection is defined by the text buffer as the region between the "insert" and "selection_bound" marks. While we could move the marks around directly, calling selectRange is more efficient and convenient. Here, we select the first word:

```
start_iter <- buffer$getStartIter()$iter
end_iter <- start_iter$copy(); end_iter$forwardWordEnd()
buffer$selectRange(start_iter, end_iter)
```

GtkTextBuffer provides some convenience methods for interaction with the clipboard: copyClipboard, cutClipboard, and pasteClipboard. To use these, we first need a clipboard object:

```
clipboard <- gtkClipboardGet()
```

We can then, for example, copy the selected text (the first word) and paste it at the end:

```
buffer$copyClipboard(clipboard)
buffer$pasteClipboard(clipboard,
override.location = buffer$getEndIter()$iter,
default.editable = TRUE)
```

The default.editable argument indicates that the pasted text should be editable. If we had passed NULL to the override.location argument, the insertion would have occurred at the cursor.

### Inserting nontext items

If desired, we can insert images and/or widgets into a text buffer. The method insertPixbuf will insert a GdkPixbuf object. The buffer will count the image as a character, although getText will obviously not return the image.

Arbitrary child widgets, like buttons, can also be inserted. First, we must create an anchor in the text buffer with createChildAnchor:

```
anchor <- buffer$createChildAnchor(buffer$getEndIter()$iter)
```

To add the widget, we call the textview method addChildAtAnchor:

```
button <- gtkButton("click me")
view$addChildAtAnchor(button, anchor)
```

![](img/b954c997605e3b9e63bd4fa3699aae4a_211_0.png)

Figure 9.7: A basic R terminal implemented using a gtkTextView widget.

### Example 9.12: A simple command-line interface

This example shows how to create a simple command-line interface with the textview widget (Figure 9.7). While few statistical applications will include a command-line widget, the example is familiar and shows several different, but useful, aspects of the widget.

We begin by defining our textview widget and retrieving its buffer. Then we specify a fixed-width font for the buffer:

```
view <- gtkTextView()
buffer <- view$getBuffer()
font <- pangoFontDescriptionFromString("Monospace")
view$modifyFont(font) # widget wide
```

We will use a few formatting tags, defined next. We do not need the tag objects as variables in the workspace as we refer to them later by name.

```
buffer$createTag(tag.name = "cmdInput")
buffer$createTag(tag.name = "cmdOutput",
weight = PangoWeight["bold"])
buffer$createTag(tag.name = "cmdError",
weight = PangoStyle["italic"], foreground = "red")
buffer$createTag(tag.name = "uneditable", editable = FALSE)
```

We define a mark to indicate the beginning of a newly entered command; and another mark tracks the end of the buffer.

```
start_cmd <- buffer$createMark("start_cmd",
buffer$getStartIter()$iter,
left.gravity = TRUE)
bufferEnd <- buffer$createMark("bufferEnd",
buffer$getEndIter()$iter)
```

There are two types of prompts needed: one for entering a new command and one for a continuation. This function adds either, depending on its argument:

```
add_prompt <- function(obj, prompt = c("prompt", "continue"),
                       set_mark = TRUE)
{
  prompt <- match.arg(prompt)
  prompt <- getOption(prompt)
  end_iter <- obj$getEndIter()
  obj$insert(end_iter$iter, prompt)
  if(set_mark)
  {
    obj$moveMarkByName("start_cmd", end_iter$iter)
    obj$applyTagByName("uneditable", obj$getStartIter()$iter,
                       end_iter$iter)
  }
}
add_prompt(buffer) ## place an initial prompt
```

This helper method writes the output of a command to the text buffer:

```
add_output <- function(obj, output, tag_name = "cmdOutput") {
  end_iter <- obj$getEndIter()
  if(length(output) > 0)
  {
    apply(output, function(i) {
      obj$insertWithTagsByName(end_iter$iter, i, tag_name)
      obj$insert(end_iter$iter, "\n", len=-1)
    })
  }
}
```

We did not arrange to truncate large outputs, but that would be a nice addition. By passing in the tag name, we can specify whether this is normal output or an error message.

This next function uses the start_cmd mark and the end of the buffer to extract the current command. The "regex" is used to parse multiline commands.

```
find_cmd <- function(obj) {
  end_iter <- obj$getEndIter()
  start_iter <- obj$getIterAtMark(start_cmd)
  cmd <- obj$getText(start_iter$iter, end_iter$iter, TRUE)
  regex <- paste("\n", getOption("continue"), "] ", sep = "")
  cmd <- unlist(strsplit(cmd, regex))
  cmd
}
```

The following function takes the current command and evaluates it using the evaluate package. It uses a hack (involving grep!) to distinguish between an incomplete command and a true syntax error.

```
require(evaluate)
eval_cmd <- function(view, cmd) {
  buffer <- view$getBuffer()
  out <- try(evaluate::evaluate(cmd, .GlobalEnv),
```
