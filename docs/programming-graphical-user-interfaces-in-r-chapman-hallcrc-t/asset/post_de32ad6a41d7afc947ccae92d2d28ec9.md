
## Part IV

### The tcltk Package

“Tool Command Language” (Tcl) is a scripting language and interpreter of that language. Originally developed in the late 1980s by John Ousterhout as a “glue” to combine two or more complicated applications, it evolved over time to find use not just as middleware, but also as a stand-alone development tool.

Tk is an extension of Tcl that provides GUI components through Tcl. Tk was first developed in 1990, again by John Ousterhout. It quickly found widespread use, as at the time it made programming GUIs for X11 easier and faster. Over the years, other graphical toolkits have evolved and surpassed this one, but Tk still has many users.

There are a large number of language bindings available for Tk, including Perl, Python, Ruby, and, through the tcltk package, R. The tcltk package was developed by Peter Dalgaard and has been included with base R since version 1.1.0. Since then, the package has been used in a number of GUI projects for R, most notably the Rcmdr GUI. The tcltk2 package provides additional bindings and bundles in some useful external Tcl code. Our focus here is limited to the base tcltk package.

Tk had a major change between versions 8.4 and 8.5, with the latter introducing themed widgets. Many widgets were rewritten and their API dramatically simplified. In tcltk there can be two different functions to construct a similar widget. For example, tklabel or ttkLabel. The latter, with the ttk prefix, corresponds to the newer themed variant of the widget. We assume the Tk version is 8.5 or higher, as this was a major step forward.1

Despite Tk’s limitations as a graphical toolkit as compared to GTK+ or Qt, the Tk libraries are widely used for R GUIs. R for Windows has been bundled with the necessary Tk version for years, so there are no installation issues for that platform. For Linux users, it is typically trivial to install the newer libraries, and for Mac OS X users, the provided binary installations include the newer Tk libraries.

1In fact, we assume version 8.5.8, which was the release accompanying R for Windows version 2.13.1.

![](img/b954c997605e3b9e63bd4fa3699aae4a_351_0.png)

Figure 17.1: A simple dialog to collect a name for later use illustrates three basic widgets: a label, entry widget, and button.

Tk has a well-documented API[10] (www.tcl.tk/man/tcl8.5). There are also several books to supplement. We consulted the one by Welch, Jones and Hobbs[1] often in the development of this material. The online sample chapter on geometry management of Walsh[13] was perused, as it provides a thorough discussion of that topic. In addition, the Tk Tutorial of Mark Roseman[9] (www.tkdocs.com/tutorial) provides much detail. R-specific documentation includes two excellent R News articles and proceedings paper[3][5][4] by Peter Dalgaard, the package author. A set of examples by James Wettenhall[14] are also quite instructive. A main use of tcltk is within the Rcmdr framework. Writing extensions for that is well documented in an R News article[6] by John Fox, the package author.

### 17.1 A first example

In this chapter we give an overview of Tk and R's interface to it through the tcltk package using the following small example of a dialog to collect a name and echo back a message (Figure 17.1). In subsequent chapters we give more detail on the various widgets provided by Tk.

```
library(tcltk)
##
```

- [10] Tcl Core Team. http://www.tcl.tk/man/tcl8.5/.
- [1] Jeffrey Hobbs Brent B. Welch, Ken Jones. Practical Programming in Tcl and Tk. Prentice Hall, Upper Saddle River, NJ, fourth edition, 2003.
- [13] Nancy Walsh. Learning Perl/Tk. Graphical User Interfaces with Perl. O'Reilly, first edition, January 1999. http://oreilly.com/catalog/9781565923140.
- [9] Mark Roseman. http://www.tkdocs.com/tutorial/.
- [5] Peter Dalgaard. A primer on the R-Tcl/Tk package. R News, 1(3):27-31, September 2001.
- [4] Peter Dalgaard. Changes to the R-Tcl/Tk package. R News, 2(3):25-27, December 2002.
- [5] Peter Dalgaard. The R-Tcl/Tk interface. In Kurt Hornik and Friedrich Leisch, editors, Proceedings of the 2nd International Workshop on Distributed Statistical Computing, 2001. ISSN 1609-395X.
- [14] James Wettenhall. http://bioinf.wehi.edu.au/~wettenhall/RTclTkExamples/.
- [6] John Fox. Extending the R Commander by "plug-in" Packages. R News, 7(3):46-52, December 2007.

```
window <- toplevel()
tkwm.title(window, "Simple dialog")
##
frame <- ttkframe(window, padding = c(3,3,12,12))
tkpack(frame, expand = TRUE, fill = "both")
##
nested_frame <- ttkframe(frame); tkpack(nested_frame)
##
label <- tklabel(nested_frame, text = "Enter your name:")
tkpack(label, side = "left")
##
text_var <- tclVar("")
entry <- tkentry(nested_frame, textvariable = text_var)
tkpack(entry)
##
button_frame <- ttkframe(frame)
tkpack(button_frame, anchor = "ne")
button <- ttkbutton(button_frame, text = "Click")
tkpack(button, side = "right")
##
handler <- function() {
  msg <- sprintf("Hello %s", tclvalue(text_var))
  print(msg)
}
tkconfigure(button, command = handler)
```

In the above, the first block defines a top-level window and the second an underlying frame container. We then define and place three widgets – a label, entry widget, and button – into a frame. Finally, we add a callback to respond when the button is clicked.

### 17.2 Interacting with Tcl

As the example above makes clear, using tcltk does not necessarily require knowing anything about the underlying Tk or Tcl workings, though it can be useful to have a rough sense of these technologies and how tcltk interfaces with them. As such, we give a quick overview.

Although both are scripting languages, the basic syntax of Tcl is unlike that of R. For example a simple string assignment would be made at tclsh, the Tcl shell with (using % as a prompt):

```
% set x {hello world}
hello world
```

Unlike R, in which braces are used to form blocks, this example shows how Tcl uses braces instead of quotes to group the words as a single string. The use of braces instead of quotes in this example is optional, but in general it isn't, as expressions within braces are not evaluated.

The example above assigns to the variable x the value of hello world.

Once assignment has been made, we can call commands on the value stored in x using the $ prefix:

```
% puts $x
hello world
```

The puts command in this usage simply writes back its argument to the terminal. Had we used braces, the argument would not have been substituted:

```
% puts {$x}
$x
```

More typical within the tcltk package is the idea of a subcommand.

For example, the string command provides the subcommand length to return the number of characters in the string.

```
% string length $x
11
```

The tcltk package provides the low-level function .Tcl for direct access to the Tcl interpreter:

```
library(tcltk)
.Tcl("set x {some text}")       # assignment
<Tcl>  some text
.Tcl("puts $x")                 # prints to stdout
some text
.Tcl("string length $x")        # call a command
<Tcl>  9
```

The .Tcl function simply sends a command as a text string to the Tcl interpreter and returns the result as an object of class tclObj (cf. ?.Tcl).

The .Tcl function can be used to read in Tcl scripts as with .Tcl("source filename"). This allows arbitrary Tcl scripts to run within an R session. Tcl packages can be read in with tclRequire.2

2The add-on package tcltk2 uses both techniques to enhance the base tcltk package with some open-source Tk extensions.

#### The tclObj class

The tcltk package creates objects with a few different classes, tclObj being the primary one (tclVar and tclwin are two other important ones). The tclObj objects print with the leading <tcl>. The string representation of objects of class tclObj is returned by tclvalue or by coercion through the as.character function. These two differ in how they treat spaces and new lines. Conversion to vectors of mode character, double, integer, and logical is possible, though, in general, direct conversion of complicated Tcl expressions is not supported. We can create objects of this class through as.tclObj.

#### Convenience functions

The Tk extensions to Tcl have a complicated command structure, and, thankfully, tcltk provides some more conveniently named functions. To illustrate, the Tcl command to configure the text property for a label object (.label) would look like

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
