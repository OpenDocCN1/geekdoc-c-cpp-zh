# 25.13 Keyboard Shortcuts for Snippet Editing

In addition to the commands in Fig. 25.6, JShell supports many keyboard shortcuts for editing code, such as quickly jumping to the beginning or end of a line, or jumping between words in a line. JShell’s command-line features are implemented by a library named JLine 2, which provides command-line editing and history capabilities. Figure 25.7 shows a sample of the shortcuts available.

| Shortcut | Description |
| :--- | :--- |
| Ctrl + a | Move cursor to beginning of line. |
| Ctrl + e | Move cursor to end of line. |
| Alt + b | Move the cursor backwards by one word. |
| Alt + f | Move the cursor forwards by one word. |
| Ctrl + r | Perform a search for the last command or snippet containing the characters you type after typing Ctrl + r. |
| Ctrl + t | Reverse the two characters to the left of the cursor. |
| Ctrl + k | Cut everything from the cursor to the end of the line. |
| Ctrl + u | Cut everything from the beginning of the line up to, but not including the character at the cursor position. |
| Ctrl + w | Cut the word before the cursor. |
| Alt + d | Cut the word after the cursor. |

Fig. 25.7 | Some keyboard shortcuts for editing the current snippet at the jshell> prompt.

# 25.14 How JShell Reinterprets Java for Interactive Use

In JShell:

+   - A main method is not required.
+   - Semicolons are not required on standalone statements.
+   - Variables do not need to be declared in classes or in methods.
+   - Methods do not need to be declared inside a class’s body.
+   - Statements do not need to be written inside methods.
+   - Redeclaring a variable, method or type simply drops the prior declaration and replaces it with the new one, whereas the Java compiler normally would report an error.
+   - You do not need to catch exceptions, though you can if you need to test exception handling.
+   - JShell ignores top-level access modifiers (public, private, protected, static, final)—only abstract (Chapter 10) is allowed as a class modifier.
+   - The synchronized keyword (Chapter 23, Concurrency) is ignored.
+   - package statements and Java 9 module statements are not allowed.