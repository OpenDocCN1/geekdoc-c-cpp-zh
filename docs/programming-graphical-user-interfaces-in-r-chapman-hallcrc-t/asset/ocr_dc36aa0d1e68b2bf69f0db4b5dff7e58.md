```
lyt[4,1] <- "Last modified"
lyt[4,2] <- (adv_modified <-
gcalendar("", format = "%Y-%m-%d", con = lyt))
```

As can be seen (Figure 4.5), we use a grid layout and a mix of the controls offered by gWidgets.

We modify our button handler so that it uses these values, if specified.

```
addHandlerChanged(btn, handler=function(h,...) {
  pattern <- glob2Rx(svalue(txt_pattern))
  start_at <- svalue(start_dir)
  modified <- NULL
  size <- NULL

  ## from advanced
  subfolders <- svalue(adv_rec)
  visible <- svalue(adv_visible)
  if((tmp <- svalue(adv_size)) != "") size <- tmp
  if((is.na(tmp <- svalue(adv_modified)))) modified <- tmp

  ## file name call
  file_names <- file_search(pattern, start_at, subfolders,
                            modified = modified,
                            size = size, visible = visible)
  dispose(search_results) # clear
  if(length(file_names))
    svalue(search_results) <- file_names
  else
    galert("No matching files found", parent = window)
})
```

# 4.5 Display of tabular data

The gtable constructor produces a widget that displays data in a tabular format from which the user can select one (or more) rows. The performance under gWidgets2Rtk2 and gWidgetsQt is much faster and able to handle larger data stores than under gWidgetstcltk, as there is no enhanced data frame model in Tcl/Tk. At a minimum, all perform well on moderate-sized data sets (ten or so columns and fewer than 500 rows).

8 The gtable widget shows clearly the tradeoffs between using gWidgets and a native toolkit under R. As will be seen in later chapters, setting up a table to display a data frame using the toolkit packages directly involve a fair amount of coding as compared to gtable, which makes it very easy. However, gWidgets provides far less functionality. For example, there is no means to adjust the formatting of the displayed text, or to embed other widgets, such as check boxes, into the tabular display.
9 For gWidgets2RGtk2, the gdfedit widget can show very large tables taking advantage of the underlying RGtk2Extras package.