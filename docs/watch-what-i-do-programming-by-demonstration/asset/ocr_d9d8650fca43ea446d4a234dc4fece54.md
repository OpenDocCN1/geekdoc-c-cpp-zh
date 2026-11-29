Nevertheless, the system does work by example, since it uses heuristics to infer generalizations from a formatted example of text. Therefore, the reader should not assume that all “by example” or “by demonstration” systems have to be based on macro recorders.

Demonstrational techniques are used in a number of places in our text formatter. The following sections provide an overview of how demonstration is used.

# Design

# Headings

The user can type in an example chapter or section heading and apply any desired formatting to it, as in Figure 1. This example can include special words, including “Chapter,” “Section,” “SubSection,” or “Appendix” (and the list of special words is easily changed), numbers in many different formats (2, 4.3.2, ii, II, etc.), separators (such as colons, hyphens, commas, etc.), decorations (such as lines and boxes), and other text. The “other text” is assumed to be a parameter to the heading. The user selects the example heading, and gives the “Save Style” command (see Figure 2-a). This command prompts for a name, and then invokes the parser which tries to guess the parts of the example. If there are any ambiguities or problems with the parsing, the user is queried. Since there is very little variability in the content, the examples are rarely ambiguous. However, if the text is something like “The 1st 4 Chapters of Computer Graphics” the system reports that it is confused. (It is not using natural language understanding; only simple pattern matching.)

From the results of the parsing, the system creates a template which is associated with the supplied name. The example is removed from the document, and replaced with a generated heading based on the template and the example text as the parameter. If the inferencing was performed correctly, this will not change the appearance of the text, except that the numbers might be updated. If the system has guessed wrong, the user can undo the guessing with a command, and supply a different example. The first example will then be ignored by the system. If the user simply cannot get the system to guess correctly, the standard WYSIWYG techniques are still available.

Each heading created with a particular style is marked with information about what style name is being used, and what the parts are. These markings are in-