# # Summary

# ## Common Pitfalls

+   - Spelling a variable name different ways in different places in a script or function.
+   - Forgetting to add the second 's' argument to the input function when character input is desired.
+   - Not using the correct conversion character when printing.
+   - Confusing fprintf and disp. Remember that only fprintf can format.

# ## Programming Style Guidelines

+   - Especially for longer scripts and functions, start by writing an algorithm.
+   - Use comments to document scripts and functions, as follows:
+     - a block of contiguous comments at the top to describe a script
+     - a block of contiguous comments under the function header for functions
+     - comments throughout any M-file (script or function) to describe each section.
+   - Make sure that the "H1" comment line has useful information.
+   - Use your organization's standard style guidelines for block comments.
+   - Use mnemonic identifier names (names that make sense, e.g., radius instead of x2) for variable names and for file names.
+   - Make all output easy to read and informative.
+   - Put a newline character at the end of every string printed by fprintf so that the next output or the prompt appears on the line below.
+   - Put informative labels on the x and y axes, and a title on all plots.
+   - Keep functions short – typically no longer than one page in length.
+   - Suppress the output from all assignment statements in functions and scripts.
+   - Functions that return a value do not normally print the value; it should simply be returned by the function.
+   - Use the array operators .*, ./, .\ , and .^ in functions so that the input arguments can be arrays and not just scalars.

| MATLAB Reserved Words |
|---|
| function | end |

| MATLAB Functions and Commands |
|---|
| type | xlabel | clf | grid |
| input | ylabel | figure | bar |
| disp | title | hold | load |
| fprintf | axis | legend | save |
| plot | | | |