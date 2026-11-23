# FIGURE 13-5 Contents of bufferpriv.h for stack-based editor

```
```cpp
/*
 * File: bufferpriv.h
 *
 * This file contains the private section of the EditorBuffer
 * class for the stack-based editor.
 */
/*
 * Implementation notes: Buffer data structure
 *
 * In the stack-based buffer model, the characters are stored in two
 * stacks. Characters before the cursor are stored in a stack named
 * "before"; characters after the cursor are stored in a stack named
 * "after". In each case, the characters closest to the cursor are
 * closer to the top of the stack. The advantage of this
 * representation is that insertion and deletion at the current
 * cursor position occurs in constant time.
 */
private:
/* Instance variables */
CharStack before;   /* Stack of characters before the cursor */
CharStack after;    /* Stack of characters after the cursor */
/* Make it illegal to copy editor buffers */
EditorBuffer(const EditorBuffer & value) { }
const EditorBuffer & operator=(const EditorBuffer & rhs) { return *this; }
```
```

# Implementing the buffer operations

In the stack model, implementing most of the operations for the editor is surprisingly easy. For example, moving backward consists of popping a character from the *before* stack and pushing it back on the *after* stack. Moving forward is entirely symmetrical. Inserting a character consists of pushing that character on the *before* stack. Deleting a character consists of popping a character from the *after* stack and throwing it away.

This conceptual outline makes it easy to write the code for the stack-based editor, which appears in Figure 13-6. Four of the commands—`insertCharacter`, `deleteCharacter`, `moveCursorForward`, and `moveCursorBackward`—contain no loops and therefore clearly run in constant time because the stack operations they call are themselves constant-time operations.