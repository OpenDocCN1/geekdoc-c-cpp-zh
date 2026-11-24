![](bbox=[0.21, 0.08, 0.76, 0.28])

Figure 3.3: Button layout for Rgtk2 (top), tcltk (middle), and qtbase (bottom). Although the same code is used for each, the different styling yields varying sizes.

```
cancel_button <- gbutton("cancel", cont = group)
addSpace(group, 12) # 6 + 12 + 6 pixels
ok_button <- gbutton("ok", cont = group)
visible(window) <- TRUE
```

**Sizing** The overall size of a ggroup container is typically determined by the way in which it is added to its parent. However, a requested size can be assigned through the size<- method.

For some toolkits the argument use.scrollwindow, when specified as TRUE, will add scroll bars to the button container so that a fixed size can be maintained. Setting a requested size in this case is a good idea. (Although it is generally considered a poor idea to use scroll bars when there is a chance the key controls for a dialog will be hidden, this can be useful for displaying lists of data).

# The gframe and gexpandedgroup containers

We discuss briefly two widgets that provide the same interface as ggroup. Much of the previous discussion applies.

Framed containers are used to link the children elements visually using a border and label. The gframe constructor produces them. In Figure 3.1 the table to select the file is nested in a frame to give the user some indication as to what to do.

For gframe the first argument, text, is used to specify the label. This can later be adjusted through the names<- method. The argument pos can be specified to adjust the label's positioning, with 0 being the left and 1 the right.