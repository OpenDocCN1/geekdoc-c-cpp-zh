
## Cross-References

There are two methods for viewing the complete list of cross-references to a location. The first method is to open a cross-references subview associated with a specific address. By positioning the cursor on an address that is the target of one or more cross-references and selecting **View ▸ Open Subviews ▸ Cross-References**, you can open the complete list of cross-references to a given location, as shown in Figure 9.3, which shows the complete list of cross-references to variable *write_it*.

![](img/a98e6704ce72da5cb46ef4ee9cbdae9a_199_0.png)

*Figure 9-3: Cross-reference display window*

The columns of the window indicate the direction (Up or Down) to the source of the cross-reference, the type of cross-reference (using the type suffixes discussed previously), the source address of the cross-reference, and the corresponding disassembled text at the source address, including any comments that may exist at the source address. As with other windows that display lists of addresses, double-clicking any entry repositions the disassembly display to the corresponding source address. Once opened, the cross-reference display window remains open and accessible via a title tab displayed along with every other open subview's title tab above the disassembly area.

The second way to access a list of cross-references is to highlight a name that you are interested in learning about and choose **Jump ▸ Jump to xref** (hotkey **Ctrl-X**) to open a dialog that lists every location that references the selected symbol. The resulting dialog, shown in Figure 9.4, is nearly identical in appearance to the cross-reference subview shown in Figure 9.3. In this case, the dialog was activated using the **Ctrl-X** hotkey with the first instance of *write_it* (**.text:0040102B**) selected.

![](img/a98e6704ce72da5cb46ef4ee9cbdae9a_199_1.png)

*Figure 9-4: Jump to cross-reference dialog*

The primary difference in the two displays is behavioral. Being a modal dialog,^1 the display in Figure 9.4 has buttons to interact with and terminate the dialog. The primary purpose of this dialog is to select a referencing location and jump to it. Double-clicking one of the listed locations dismisses the dialog and repositions the disassembly window at the selected location. The second difference between the dialog and the cross-reference subview is that the former can be opened using a hotkey or context sensitive menu from any instance of a symbol, while the latter can be opened only when you position the cursor on an address that is the target of a cross-reference and choose **View ▸ Open Subviews ▸ Cross-References**. Another way of thinking about it is that the dialog can be opened at the source of any cross-reference, while the subview can be opened only at the destination of the cross-reference.

An example of the usefulness of cross-reference lists might be to rapidly locate every location from which a particular function is called. Many people consider the use of the C `strcpy`^2 function to be dangerous. Using cross-references, locating every call to `strcpy` is as simple as finding any one call to `strcpy`, using the **Ctrl-X** hotkey to bring up the cross-reference dialog, and working your way through every call cross-reference. If you don't want to take the time to find `strcpy` used somewhere in the binary, you can even get away with adding a comment with the text `strcpy` in it and activating the cross-reference dialog using the comment.^3

### Function Calls

A specialized cross-reference listing dealing exclusively with function calls is available by choosing **View ▸ Open Subviews ▸ Function Calls**. Figure 9.5 shows the resulting dialog, which lists all locations that call the current function (as defined by the cursor location at the time the view is opened) in the upper half of the window and all calls made by the current function in the lower half of the window.

![](img/a98e6704ce72da5cb46ef4ee9cbdae9a_200_0.png)

*Figure 9-5: Function calls window*

Here again, each listed cross-reference can be used to quickly reposition the disassembly listing to the corresponding cross-reference location. Restricting ourselves to considering function call cross-references allows us to think about more abstract relationships than simple mappings from one address to another, and instead consider how functions relate to one another. In the next section, we show how IDA takes advantage of this by providing several types of graphs, all designed to assist you in interpreting a binary.

## IDA Graphing

Because cross-references relate one address to another, they are a natural place to begin if we want to make graphs of our binaries. By restricting ourselves to specific types of cross-references, we can derive a number of useful graphs for analyzing our binaries. For starters, cross-references serve as the edges (the lines that connect points) in our graphs. Depending on the type of graph we wish to generate, individual nodes (the points in the graph) can be individual instructions, groups of instructions called basic blocks, or entire functions. IDA has two distinct graphing capabilities: an external graphing capability utilizing a bundled graphing application and an integrated, interactive graphing capability. Both of these graphing capabilities are covered in the following sections.

### IDA External (Third-Party) Graphing

IDA’s external graphing capability utilizes third-party graphing applications to display IDA-generated graph files. For Windows versions prior to 6.1, IDA ships with a bundled graphing application named *wingraph32*.^4 For IDA 6.0, non-Windows versions of IDA are configured to use the *dotty*^5 graph viewer by default. Beginning with IDA 6.1, all versions of IDA ship with and are configured to use the *xwingraph*^6 graph viewer, which is a cross-platform Qt port of *wingraph32*. While the *dotty* configuration options remain visible for Linux users, they are commented out by default. The graph viewer used by IDA may be configured by editing the `GRAPH_VISUALIZER` variable in `<IDADIR>/cfg/ida.cfg`.

Whenever an external-style graph is requested, the source for the graph is generated and saved to a temporary file; then the designated third-party graph viewer is launched to display the graph. IDA supports two graph specification languages, Graph Description Language^7 (GDL) and the DOT^8 language utilized by the *graphviz*^9 project. The graph specification language used by IDA may be configured by editing the `GRAPH_FORMAT` variable in `<IDADIR>/cfg/ida.cfg`. Legal values for this variable are `DOT` and `GDL`. You must ensure that the language you specify here is compatible with the viewer you have specified in `GRAPH_VISUALIZER`.

Five types of graphs may be generated from the **View ▸ Graphs** submenu. Available external mode graphs include the following:

- Function flowchart
- Call graph for the entire binary
- Graph of cross-references to a symbol
- Graph of cross-references from a symbol
- Customized cross-reference graph

For two of these, the flowchart and the call graph, IDA is capable of generating and saving GDL (not DOT) files for use independently of IDA. These options may be found on the **File ▸ Produce file** submenu. Saving the specification file for other types of graphs may be possible if your configured graph viewer allows you to save the currently displayed graph. A number of limitations exist when dealing with any external graph. First and foremost is the fact that external graphs are not interactive. Manipulation of displayed external graphs is limited by the capabilities of your chosen external graph viewer (often only zooming and panning).

### Basic Blocks

In a computer program, a *basic block* is a grouping of one or more instructions with a single entry to the beginning of the block and a single exit from the end of the block. In general, other than the last instruction, every instruction within a basic block transfers control to exactly one successor instruction within the block. Similarly, other than the first instruction, every instruction in a basic block receives control from exactly one *predecessor* instruction within the block. For the purposes of basic block determination, the fact that function call instructions transfer control outside the current function is generally ignored unless it is known that the function being called fails to return normally. An important behavioral characteristic of basic blocks is that once the first instruction in a basic block is executed, the remainder of the block is guaranteed to execute to completion. This can factor significantly into runtime instrumentation of a program, since it is no longer necessary to set a breakpoint on every instruction in a program or even single-step the program in order to record which instructions have executed. Instead, breakpoints can be set on the first instruction of each basic block, and as each breakpoint is hit, every instruction in its associated block can be marked as executed. The Process Stalker component of Pedram Amini's PalMet* framework performs in exactly this manner.

### External Flowcharts

With the cursor positioned within a function, **View ▸ Graphs ▸ Flow Chart** (hotkey **F12**) generates and displays an external flowchart. The flowchart display is the external graph that most closely resembles IDA's integrated graph-based disassembly view. These are not the flowcharts you may have been taught during an introductory programming class. Instead, these

***Footnotes***

1. A modal dialog must be closed before you can continue normal interaction with the underlying application. Modeless dialogs can remain open while you continue normal interaction with the application.
2. The C `strcpy` function copies a source array of characters, up to and including the associated null termination character, to a destination array, with no checks whatsoever that the destination array is large enough to hold all of the characters from the source.
3. When a symbol name appears in a comment, IDA treats that symbol just as if it was an operand in a disassembled instruction. Double-clicking the symbol repositions the disassembly window, and the right-click context-sensitive menu becomes available.
4. Hex-Rays makes the source for *wingraph32* available at http://www.hex-rays.com/idapro/freefiles/wingraph32_src.zip.
5. *dotty* is a graph viewing tool included as part of the *graphviz* project.
6. Hex-Rays makes the source for *qwingraph* available at http://www.hex-rays.com/idapro/freefiles/qwingraph_src.zip.
7. A GDL reference can be found at http://www.absint.com/aisee/manual/windows/node58.html.
8. A DOT reference can be found at http://www.graphviz.org/doc/info/lang.html.
9. See http://www.graphviz.org/.

*Please see http://pedram.redhive.com/code/palmet/.
