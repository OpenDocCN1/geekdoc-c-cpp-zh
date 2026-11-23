# FIGURE 13-8 List-based implementation of the editor buffer (continued)

```
/*
 * Implementation notes: deleteCharacter
 *
 * The steps necessary to delete a character are:
 * 1. Remove the current cell by pointing to its successor.
 * 2. Free the cell to reclaim the memory.
 */
void EditorBuffer::deleteCharacter() {
   if (cursor->link != NULL) {
      Cell *oldCell = cursor->link;
      cursor->link = cursor->link->link;
      delete oldCell;
   }
}
/*
 * Implementation notes: showContents
 *
 * The first for loop uses the standard linked-list pattern to loop through
 * the cells in the linked list.  The second loop marks the cursor position.
 */
void EditorBuffer::showContents() {
   for (Cell *cp = start->link; cp != NULL; cp = cp->link) {
      cout << ' ' << cp->ch;
   }
   cout << endl;
   for (Cell *cp = start; cp != cursor; cp = cp->link) {
      cout << " ";
   }
   cout << " ^" << endl;
}
```

# Computational complexity of the linked-list buffer

From the discussion in the preceding section, it is easy to add another column to the complexity table showing the cost of the fundamental editing operations as a method of the number of characters in the buffer. The new table, which includes the data for all three implementations, appears in Table 13-4.

Unfortunately, the table for the list structure representation still contains two _O_(_N_) operations, moveCursorBackward and moveCursorToEnd. The problem with this representation is that the link pointers impose a preferred direction on the implementation: moving forward is easy because the pointers move in the forward direction.