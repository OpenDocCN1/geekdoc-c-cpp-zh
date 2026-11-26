| Tag/Attribute | Function |
| :--- | :--- |
| `<frame />` | Defines a single frame within a `<frameset>`. |
| Attributes | |
| `src="url"` | The URL of the document to be displayed in this frame. |
| `id="name"` | A name to be used for targeting this frame with the target attribute in `<a href>` links; compliant with XHTML. |
| `name="name"` | A name to be used for targeting this frame with the target attribute in `<a href>` links. Will eventually be replaced by id but for the time being is still useful because it works in current web browsers. |
| `scrolling="yes/no/auto"` | Determines whether a frame has scrollbars. Possible values are yes, no, and auto. |
| `noresize="noresize"` | Prevents the user from resizing this frame (and possibly adjacent frames) with the mouse. |
| `<frameset>...</frameset>` | Divides the main window into a set of frames that can each display a separate document. |
| `rows="numrows"` | Splits the window or frameset vertically into a number of rows specified by a number (such as 7), a percentage of the total window width (such as 25%), or an asterisk (*) indicating that a frame should take up all the remaining space or divide the space evenly between frames (if multiple * frames are specified). |
| `cols="numcols"` | Works similar to rows, except that the window or frameset is split horizontally into columns. |
| `frameborder="1/0"` | Specifies whether to display a border for a frame. Options are 1 (yes) and 0 (no). |
| `<noframes>...</noframes>` | Provides an alternative document body in `<frameset>` documents for browsers that do not support frames (usually encloses `<body>...</body>`). |
| `<iframe>...</iframe>` | Creates an inline frame; accepts all the same attributes as does `<frame />` and can be styled with CSS. |