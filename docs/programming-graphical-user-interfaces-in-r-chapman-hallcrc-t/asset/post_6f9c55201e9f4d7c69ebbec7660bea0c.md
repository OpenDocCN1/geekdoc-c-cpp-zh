
## 14.8 Single-line text

As seen in previous examples, a widget for entering or displaying a single line of text is provided by the QLineEdit class:

```
edit <- Qt$QLineEdit("Initial contents")
```

The text property holds the current value:

```
edit$text
```

```
[1] "Initial contents"
```

Here we select the text, so that the initial contents are overwritten when the user begins typing:

```
edit$setSelection(start = 0, length = nchar(edit$text))
```

```
edit$selectedText
```

```
[1] "Initial contents"
```

If dragEnabled is TRUE, the selected text can be dragged and dropped on the appropriate targets.

By default, the line edit displays the typed characters. Other echo modes are available, as specified by the echoMode property. For example, the QLineEdit$Password mode will behave as a password entry, echoing only asterisks.

In Qt versions 4.7 and above, we can specify placeholder text that fills the entry if it is empty and unfocused. Typically, this text indicates to the user the expected contents of the entry:

```
edit$text <- ""
edit$setPlaceholderText("Enter some text here")
```

The editingFinished signal is emitted when the user has committed the edit, typically by pressing the return key, and the input has been validated:

```
qconnect(edit, "editingFinished", function() {
  message("Entered text: ", edit$text, "")
})
```

To respond to any editing, without waiting for it to be committed, requires connecting to the textEdited signal. The newly entered text is passed to the callback.

The selectionChanged signal reports selection changes.

### Completion

Using the QCompleter framework, a list of possible words can be presented for completion when text is entered into a QLineEdit.

### Example 14.2: Implementing completion of Qt classes and methods

This example shows how completion can assist in exploring the classes and namespaces of the Qt library. A form layout arranges two line edit widgets — one to gather a class name and one for method and property names. See Figure 14.8 to see this widget example embedded into a web page.

```
class_browser <- Qt$QWidget()
layout <- Qt$QFormLayout()
class_browser$setLayout(layout)
layout$addRow("Class name", class_edit <- Qt$QLineEdit())
layout$addRow("Method name", method_edit <- Qt$QLineEdit())
```

Next, we construct the completer for the class entry, listing the components of the "Qt" environment with 1s:

```
class_completer <- Qt$QCompleter(ls(Qt))
class_edit$setCompleter(class_completer)
```

The completion for the methods depends on the class. As such, we update the completion when editing is finished for the class name:

```
qconnect(class_edit, "editingFinished", function() {
  class_name <- class_edit$text()
  if(class_name == "") return()
  class_object <- get(class_name, envir = Qt)
  if(!is.null(class_object)) {
    method_completer <- Qt$QCompleter(ls(class_object()))
    method_edit$setCompleter(method_completer)
  }
})
```

### Masks and validation

QLineEdit has various means to restrict and validate user input. The maxLength property restricts the number of allowed characters. Beyond that, there are two mechanisms for validating input: masks and QValidator. An input mask is convenient for restricting input to a simple pattern. We could, for example, force the input to conform to the pattern of a United States Social Security number:

```
edit$InputMask <- "999-99-9999"
```

![](img/b954c997605e3b9e63bd4fa3699aae4a_291_0.png)

Figure 14.7: A dialog to collect argument for a call to read.csv.

Please see the API documentation of QLineEdit for a full description of the format of an input mask.

As illustrated in Example 12.2, QValidator is a much more general validation mechanism, where the value in the widget is checked by the validator before being committed.

### Example 14.3: A dialog for calling read.csv

We illustrate some of the widgets and dialogs discussed in this chapter in the following example, which gathers arguments needed to import a file into R through read.csv. Figure 14.7 shows the finished GUI. We use a form layout to organize our controls, but first we need to define them.

We use a named list below to store our controls:

```
controls <- list()
controls$file <- Qt$QPushButton("click to select...")
##
controls$header <- Qt$QCheckBox()
controls$header$setChecked(TRUE)    # no name
##
controls$sep <- Qt$QComboBox()
controls$sep$addItems(sprintf("%s", c("'", '"', ";", ",", "\\t")))
controls$sep$setEditable(TRUE)
##
controls$quote <- Qt$QLineEdit(""")
##
controls$fill <- Qt$QCheckBox()
controls$fill$setChecked(TRUE)
```

The names of the list will become the label associated with the corresponding control. A button is chosen for the file, which we will later use to open a file selection dialog. Otherwise, the controls have a fairly obvious mapping to the arguments of read.csv.

To illustrate radio buttons, we use a set of them to select the comment character argument. Here we store the container in the list and create a separate (global) variable to hold the radio-button widgets themselves.

```
controls$comment.char <- Qt$QGroupBox() # container
comment.char <- lapply(sprintf("%s", c("", "#", "%")),
Qt$QRadioButton, controls$comment.char)
comment.char[[1]]$setChecked(TRUE)
## manage
comment.char.bg <- Qt$QButtonGroup()
apply(comment.char, comment.char.bg$addButton)
## layout
layout <- Qt$QVBoxLayout()
controls$comment.char$setLayout(layout)
apply(comment.char, layout$addWidget)
```

The variable name uses a simple line-edit widget to which we add an instructional placeholder. We also populate its auto-completion database with the current global workspace variable names.

```
controls$name <- Qt$QLineEdit("")
controls$name$setPlaceholderText("Variable name to store data")
completer <- Qt$QCompleter(ls(.GlobalEnv))
controls$name$setCompleter(completer)
```

The form layout goes quickly, as we can iterate over the list components:

```
form_layout <- Qt$QFormLayout()
maply(form_layout$addRow, names(controls), controls)
```

A dialog button box ensures consistency with the operating-system conventions.

```
button_box <-
Qt$QDialogButtonBox(Qt$QMessageBox$Cancel |
Qt$QMessageBox$Ok)
```

We use a simple widget to lay out the form and the buttons.

```
window <- Qt$QWidget()
window$windowTitle <- "Read csv file"
window$setLayout(window_layout <- Qt$QVBoxLayout())
window_layout$addWidget(form_layout)
window_layout$addWidget(button_box)
```

At this point, the widgets are set up and laid out. We turn to the task of adding interactivity. First, the file button, when clicked, should open a file-selection dialog. If a file load is successful, we change the label on the button to indicate the selection, using the global `filename` to store the value.

```
filename <- NULL
qconnect(controls$file, "clicked", function() {
    name_filter <- "CSV file (*.csv);; All files (*.*)"
    filename <<- Qt$QFileDialog$getOpenFileName(window,
        "Select a CSV file...", getwd(), name_filter)
    if(!is.null(filename)) {
        SetVariableText(val, filename)
        controls$file$setText(basename(filename))
    }
})
```

We connect to the signals on the dialog button box. The rejected callback simply hides the dialog. The accepted callback is more complex. After checking that a file and variable name have been selected, we gather the values from the dialog through various means. These are stored in the list `args` below. Finally, once the arguments are collected, we execute the call to `read.csv`.

```
qconnect(button_box, "rejected", function() window$hide())
qconnect(button_box, "accepted", function() {
    if(!is.null(filename) && nchar(controls$name$text) > 0) {
        args <- list(file=filename,
            header=controls$header$checked,
            sep=controls$sep$currentText,
            quote=controls$quote$text,
            fill=controls$fill$checked
        )
        args$comment.char <- comment.char.bg$checkedButton()$text
        val <- do.call("read.csv", args)
        assign(controls$name$text, val, .GlobalEnv)
        window$hide()
    } else {
        Qt$QMessageBox$warning(parent = window,
            title = "Warning!",
            text = "You need to select a file and variable name")
    }
})
```
