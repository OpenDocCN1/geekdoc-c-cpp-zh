# Getting text

The `tktext get` subcommand is used to retrieve the text in the buffer. We specify what part of the text buffer should be returned using indices. The following shows how to retrieve the entire contents of the buffer:

```
```
value <- tkget(txt_widget, "1.0", "end")
as.character(value)    # wrong way
```
```

```
```
[1] "Lorem" "ipsum" "dolor" "sit"   "amet,"
```
```

```
```
tclvalue(value)
```
```

```
```
[1] "Lorem ipsum dolor\nsit amet,\n"
```
```

The return value is of class tclObj. The above example shows that coercion to character should be done with tclvalue and not as.character to preserve the distinction between spaces and line breaks.

# Indices

As with the entry widget, several commands take indices to specify position within the text buffer. Only, for the multiline widget are both a line and character needed in some instances. These indices can be specified in many ways. We can use row and character numbers separated by a period in the pattern line.char. The line is 1-based; the column 0-based (e.g. 1.0 says start on the first row and first character). In general, we can specify any line number and character on that line, with the keyword end to refer to the last character on the line.

Text buffers may carry transient marks. Predefined marks include end, to specify the end of the buffer, insert, to track the insertion point in the text buffer were the user to begin typing, and current, which follows the character closest to the mouse position.

The specification

```
```
value <- tkget(txt_widget, "1.0", "end")
```
```

uses the index 1.0 to refer to the beginning of the buffer and the mark "end" to refer to the character after the end.

As well, pieces of text may be tagged. The format tag.first and tag.last index the range of the tag tag. Marks and tags are described further below. If the x-y position of the spot is known (through percent substitutions, say) the index can be specified by position, as x.y.

Indices can also be adjusted relative to the above specifications. This adjustment can be by a number of characters (chars), index positions (indices), or lines. For example, insert + 1 lines refers to one line under the point. The values linestart, lineend, wordstart, and wordend are also available. So, insert linestart refers to the beginning of the line from the insert point, end -1 wordstart refers to the beginning of the last