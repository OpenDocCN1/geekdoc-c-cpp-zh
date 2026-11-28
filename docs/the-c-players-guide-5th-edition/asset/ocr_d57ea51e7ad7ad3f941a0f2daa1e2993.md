![](bbox=[0.27, 0.05, 0.85, 0.23])

The cursor's location shows up as a blue line, crossing the whole scrollbar area.

On the left edge of the scrollbar, you will see yellow and green marks that indicate the editing status of the file. Yellow means the code has been edited but not saved. Green means it has been edited since the file was last opened, but it has been saved.

On the right edge of the scrollbar are red, green, and gray marks. These indicate errors, warnings, and suggestions about your code. Errors are red, warnings are green, and suggestions are gray. I try to leave files in a clean state, so I use these markers to ensure that I don't leave any issues behind when I walk away from a file.

While the scrollbar gives you a file-wide view of things, the code within the editor also has markers and annotations for errors, warnings, and suggestions, usually in the form of a squiggly underline of the relevant code.

# Code Navigation

There are a lot of tools in the editor for getting around in your code.

Ctrl + Click on a code element, and you will jump to its definition. This is great when you say, “Wait, what is this method/class/thing again?” Ctrl + Click to jump over and see!

Right-click on a code element and choose Find All References to see where something is used. The results will appear in the Search Window (usually at the bottom).

As you begin jumping around in the code, you will find two other shortcut keys helpful: Ctrl + - and Ctrl + Shift + -. (That is the minus key by the 0 key.) Ctrl + - will take you back to the last place you were editing, while Ctrl + Shift + - takes you forward.

Ctrl + T opens the Go to All search, which lets you find types, methods, etc., by name.

Ctrl + F will let you search for text in the current file, while Ctrl + Shift + F will look across in the solution.

# IntelliSense

IntelliSense is a feature in the editor that surfaces useful information while typing and performs auto-complete. As you start typing, IntelliSense pop up below what you’re typing with suggestions and information. IntelliSense can save you from all sorts of typo-related mistakes, refresh your memory at precisely the right time, and save you from typing long, descriptive names.

To illustrate, let’s say I want to do the traditional Console.WriteLine(“Hello, World!” ); I begin by typing the initial “C”, which triggers IntelliSense.