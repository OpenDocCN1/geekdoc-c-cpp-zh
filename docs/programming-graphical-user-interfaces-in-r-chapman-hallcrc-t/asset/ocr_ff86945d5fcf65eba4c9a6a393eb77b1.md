```
header <- view->horizontalHeader()
header->stretchLastSection <- TRUE
```

To avoid the last column being too large, we can set pixel widths on the other columns. The simplest approach is to set the defaultSectionSize property, which gives all of the columns (except for the last) the same initial size:

```
header->defaultSectionSize <- 150
header->stretchLastSection <- TRUE
```

This usually yields an appropriate initial sizing. To resize specific columns, we could call resizeSection. Although specifying exact pixel sizes is inherently inflexible, the user is still free to adjust the column widths.

If, instead, we wish to pack a table so that it is not expanding, it may be desirable to initialize the column widths so that the columns optimally fit their contents:

```
view->resizeColumnsToContents()
```

This will need to be called each time the contents change.

By default, the size is always under control of the user (and the programmer, although this depends on the resize mode. The resizeMode property represents the default resize mode for all columns, and it defaults to "Interactive". The other modes are "Fixed", "Stretch" (expanding), and "ResizeToContents" (constrained to width needed to fit contents). The setResizeMode() method changes the resize mode of a specific column. Below, we make all of our columns expand:

```
header->resizeMode(Qt$QHeaderView$Stretch)
```

The drawback to any of these modes is that the resizing is no longer interactive: the user cannot tweak the column widths.

When the size of a column is reduced such that it can no longer naturally display its contents, special logic is needed. By default, QTableView will wrap text at word boundaries. This is controlled by the wordWrap property. When a single word is too long, the text will be ellipsized, i.e., truncated and appended with "...". This can be disabled with

```
view->textElideMode <- Qt$Qt$ElideNone
```

When the user attempts to reduce the size of a column to the point where ellipsizing would be necessary, it may be preferable to reduce instead the widths of the other columns. This mode is enabled with

```
header->cascadingSectionResizes <- TRUE
```