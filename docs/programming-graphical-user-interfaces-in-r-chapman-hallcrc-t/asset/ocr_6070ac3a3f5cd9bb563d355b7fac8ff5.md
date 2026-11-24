**The tclObj class** The tcltk package creates objects with a few different classes, tclObj being the primary one (tclVar and tclwin are two other important ones). The tclObj objects print with the leading <tcl>. The string representation of objects of class tclObj is returned by tclvalue or by coercion through the as.character function. These two differ in how they treat spaces and new lines. Conversion to vectors of mode character, double, integer, and logical is possible, though, in general, direct conversion of complicated Tcl expressions is not supported. We can create objects of this class through as.tclObj.

**Convenience functions** The Tk extensions to Tcl have a complicated command structure, and, thankfully, tcltk provides some more conveniently named functions. To illustrate, the Tcl command to configure the text property for a label object (.label) would look like

```
% .label configure -text "new text"
```

The tcltk package provides a corresponding function tkconfigure. The above would be done in an R-like way (assuming label is a label object):

```
tkconfigure(label, text = "new text")
```

The Tk API for tklabel configure subcommand is

```
pathName configure ?option? ?value option value ...?
```

The pathName is the ID of the label widget. This can be found from the object label above, in label$ID, or in some cases is a return value of some other command call. In the Tk documentation, paired question marks indicate optional arguments. In this case, we can specify nothing, returning a list of all options; just an option, to query the configured value; the option with a value, to modify the option; or possibly more than one at a time. For commands such as configure, there will usually correspond a function in R of the same name with a tk prefix, as in the case tkconfigure.

To make consulting the Tk manual pages easier in the text we would describe the configure subcommand as tklabel configure [options]. (The R manual pages simply redirect the reader to the original Tk documentation; understanding this is important to reading the API.) However, if such a function shortcut is present, we will typically use the shortcut when we illustrate code.

Some subcommands have further subcommands. An example is with setting the selection. In the R function, the second command is appended with a dot, as in tkselection.set. (There are a few necessary exceptions to this.)