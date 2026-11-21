![](bbox=[0.126, 0.073, 0.875, 0.325])

FIGURE 6.16 The Quick Find tool.

The search box drop-down holds the last 20 strings used in a find operation, making it easy to reuse a previous search. Just select the string from the list.

# Fine-Tuning Your Search

The Quick Find window also hosts options for fine-tuning your search via a small toolbar at the bottom edge of the Find window:

+   Match Case causes the search to be executed against the exact case you used in the Find What drop-down.

+   Match Whole Words forces the search to match on the entire string as entered in the Find What drop-down.

+   Use Regular Expression changes how the search engine performs matching on the string you have entered into the search box. A standard search does a character match for the target string. By selecting this option, however, you can instead use a full-blown regular expression to perform even more intricate searches. For instance, checking this box and then entering `\b[0-9]{9}\b` would return all matches for a nine-digit number.

+   Scope alters the area that the search operation functions over. Your selections in the drop-down here include the currently selected block of code, the current document, all open documents, all documents in the current project, and all documents in the entire solution.

# Note

Although a complete discussion of regular expressions is beyond the scope of this book, you should note that the Replace With box is capable of supporting tagged expressions. For more information on how you might use this to your advantage during replace operations, consult a regular expression reference manual and look at the MSDN Regular Expressions help topic for Visual Studio.