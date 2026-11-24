```
```
notebook$addTab(Qt$QPushButton("page 1", "page 1")
icon <- Qt$QIcon("small-R-logo.jpg")
notebook$addTab(Qt$QPushButton("page 2"), icon, "page 2")
```
```

As shown in the second call to addTab, we can provide an icon to display next to the tab label. We can also add a tooltip for a specific tab, using 0-based indexing:

```
```
notebook$setTabToolTip(0, "This is the first page")
```
```

The currentIndex property holds the 0-based index of the active tab.

We make the second tab active:

```
```
notebook$currentIndex <- 1
```
```

The tabs can be positioned on any of the four sides of the notebook; this depends on the tabPosition property. By default, the tabs are on top, or "North". We move them to the bottom:

```
```
notebook$tabPosition <- Qt$QTabWidget$South
```
```

Other features include close buttons, movable pages by drag-and-drop, and scroll buttons for when the number of tabs exceeds the available space. We enable all of these:

```
```
notebook$tabsClosable <- TRUE
qconnect(notebook, "tabCloseRequested", function(index) {
    notebook$removeTab(index)
})
notebook$movable <- TRUE
notebook$usesScrollButtons <- TRUE
```
```

We would need to connect to the tabCloseRequested signal to actually close the tab when the close button is clicked.

# Example 13.2: A help-page browser

This example shows how to create a help browser using the QWebView class to show web pages. The only method from this class we use is setUrl. The key to this is informing browseURL to open web pages using an R function, as opposed to the default system browser.

```
```
qsetClass("HelpBrowser", Qt$QTabWidget, function(parent=NULL) {
    super(parent)
    #
    this$tabsClosable <- TRUE
    qconnect(this, "tabCloseRequested", function(index) {
        this$removeTab(index)
    })
    this$movable <- TRUE; this$usesScrollButtons <- TRUE
    #
    this$browser <- getOption("browser")
}
```
```