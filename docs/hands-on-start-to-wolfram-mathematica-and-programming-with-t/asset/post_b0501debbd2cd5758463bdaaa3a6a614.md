
![](img/60910083cb2403a38f4aea323205abb9_122_0.png)

## Conclusion

If you do not want a notebook to be edited, but you want your collaborators to be able to continue the work you have already started, you should ask them to duplicate the file by clicking the File menu and choosing **Duplicate**. This will allow your collaborator to have their own copy of the notebook, and then they can make changes or experiment without overwriting the original document.

The owner of a Mathematica Online notebook can also add viewers to a notebook. Viewers do not need to have a Mathematica Online subscription, but they will need to sign up for a free account before they can view the content of the shared notebook. Mathematica Online users receive a certain number of free viewer accounts that they can associate with their notebooks, with the option to purchase more accounts as needed.

Mathematica has uniquely flexible options to share work, ranging from sharing very rich notebook files with other Mathematica users to sharing mouse-driven applications to be run with the free CDF Player. Other options outside the scope of this book include running a Mathematica kernel on a file server with a web browser as the interface, using Wolfram Language code as an API linked to another program or having a private cloud of Wolfram technology hosted for your organization.

## Exercises

- 1. Create a new notebook with a section cell that contains the text "Chapter 8: Sharing Mathematica Documents." Add an input cell to solve the equation 3x + 1 = 7x – 9 for x. Add another input cell to plot sin(x)/x, where x goes from –10 to 10.
- 2. Add a Manipulate command to plot sin(x y)/x, where x goes from –10 to 10 and y goes from 1 to 5, and include the appropriate option to restrict the plot range from –1 to 5.
- 3. Save the notebook from Exercise 2 as a PDF and open the resulting file to view its contents.
- 4. Save the notebook from Exercise 2 as HTML and open the resulting webpage with a web browser. (Note: you do not need to upload the files to a web server; you can view them on your machine locally.)
- 5. Save the plot of sin(x)/x as a JPEG file.
- 6. Save the notebook from Exercise 2 to the Wolfram Cloud.
- 7. Log in to Mathematica Online and open the file that was saved in Exercise 6.
- 8. Add a viewer to the file that was saved in Exercise 6.
- 9. Add a collaborator to the file that was saved in Exercise 6.
- 10. Remove the viewers and collaborators who were added in Exercises 8 and 9.

## CHAPTER 9 Finding Help

### Introduction

Mathematica is extremely easy to get started with, and new users can quickly master the basics. Since Mathematica is built upon the Wolfram Language, however, there are thousands of commands available, spanning areas as diverse as mathematics, physical science, life science, engineering, computer science, data science, economics, business and most other major technical disciplines. Because there are so many commands available, Mathematica has a comprehensive documentation system that contains hundreds of thousands of examples. This makes the documentation an excellent place to grab a quick example of how to do something, as well as a destination for detailed information about the intricacies of functions and notes about their implementation.

### Getting Help while Working

Mathematica's Code Assist technology makes help only a click away by providing command completion, function templates and quick access to the documentation as function names are typed. There may be times when a quick refresher on the syntax for a command is needed, and for those instances, the ? operator can be used to retrieve a brief snippet about the command in question.

```
?Plot

Plot[f, {x, xmin, xmax}] generates
    a plot of f as a function of x from xmin to xmax.
Plot[{f1, f2, ...}, {x, xmin, xmax}] plots several functions fi.
Plot[{..., w[fi], ...}, ...] plots fi with features defined by the symbolic wrapper w.
Plot[..., {x} ∈ reg] takes the variable x to be in the geometric region reg. >>
```

The results returned by the ? operator are similar to the ones displayed by Code Assist when it shows available command templates, but ? can also be used with the * wild card operator to find lists of commands that match the given pattern, such as to find all of the commands that start with the letters Plot.

### ? Plot*

| System` | | |
|---|---|---|
| Plot | PlotLabels | PlotRangeClipping |
| Plot3D | PlotLayout | PlotRangeClipPlanesStyle |
| Plot3Matrix | PlotLegends | PlotRangePadding |
| PlotDivision | PlotMarkers | PlotRegion |
| PlotJoined | PlotPoints | PlotStyle |
| PlotLabel | PlotRange | PlotTheme |

You can use multiple wild cards in this type of search, so evaluating `?"*Plot*"` will show all commands that start with `Plot` (like `Plot3D`), end with `Plot` (like `ListPlot`) or have `Plot` somewhere in the middle (like `ListPlot3D`).

Clicking one of the symbol names returned from such a search (like `Plot3D`) will print a definition box, similarly to evaluating `?` and that symbol name directly (like `?Plot3D`).

### ? Plot*

| System` | | |
|---|---|---|
| Plot | PlotLabels | PlotRangeClipping |
| Plot3D | PlotLayout | PlotRangeClipPlanesStyle |
| Plot3Matrix | PlotLegends | PlotRangePadding |
| PlotDivision | PlotMarkers | PlotRegion |
| PlotJoined | PlotPoints | PlotStyle |
| PlotLabel | PlotRange | PlotTheme |

```
Plot3D[f, {x, xmin, xmax}, {y, ymin, ymax}] generates

a three-dimensional plot of f as a function of x and y.

Plot3D[{f1, f2, ...}, {x, xmin, xmax}, {y, ymin, ymax}] plots several functions.

Plot3D[..., {x, y} ∈ reg] takes variables

{x, y} to be in the geometric region reg. >>
```

Clicking the chevrons icon in a definition box will open a new window to show the documentation for the specific function.

Another way to open the documentation for a specific function is to highlight the function name (or to place the cursor at the end of its name), click the Help menu and choose Find Selected Function. There is also a keyboard shortcut for this, which can be seen when the Help menu is opened.

### Navigating the Documentation

While it can be very useful to open a specific command's documentation, it is also important to understand the general organizational structure of the documentation system so that it can be used to browse information even when a specific command name is not known. To view the documentation, click the Help menu and choose Wolfram Documentation. A home page with tiled areas of functionality is displayed, and these tiles can be clicked to reveal links to more specific information. There is also a search bar at the top to look for command names, general topics or keywords of interest.

![](img/60910083cb2403a38f4aea323205abb9_126_0.png)

There are four main types of Documentation Center pages: function pages, guide pages, tutorial pages and "How tos."

- Every command in Mathematica has a function page with a syntax definition and often includes several examples of how to use that function.
- Guide pages are topical in nature and provide links to commands relevant to that particular topic.
- Tutorial pages explain how to use Mathematica for particular tasks and read more like textbooks than the reference manual approach that function pages use.
- "How tos" are concise, step-by-step examples of performing specific operations in Mathematica.

Function pages are very important to understanding how a particular command works. Function pages can be accessed directly through Code Assist menus, by clicking the chevrons in the definition box returned from the ? operator, by browsing guide pages or by using the search bar in the documentation window.

> If you know the exact name for a Wolfram Language command, typing it into the documentation's search bar and pressing Return or clicking the search icon will open that particular command's function page. It is important that the exact name, including capitalization, is used. Searching for "Plot" without the quotes will open the function page for the Plot command, but searching for "plot" will return a list of search results that include that phrase.

Each function page starts with a definition of the syntax for the function, followed by a Details and Options section. The Details and Options section is aptly named, providing details that may include notes about implementation of the function, a list of the default values for that function's options and notes about subtleties related to execution of the command. While this section contains a wealth of knowledge, many new users can safely forgo a thorough examination of this material until a specific need arises.

The next part of a function page is the Examples section, which may include subsections such as Basic Examples, Scope, Generalizations & Extensions, Options, Applications, Properties & Relations and Neat Examples.

Basic Examples is an excellent way to get a quick snapshot of how the function works, with examples that typically illustrate the multiple ways that a function can be used. For example,
