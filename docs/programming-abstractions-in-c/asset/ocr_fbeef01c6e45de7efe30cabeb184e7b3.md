TABLE 13-4 Computational complexity of the three buffer models

| Operation | Array | Stack | List |
|---|---|---|---|
| moveCursorForward | O(1) | O(1) | O(1) |
| moveCursorBackward | O(1) | O(1) | O(N) |
| moveCursorToStart | O(1) | O(N) | O(1) |
| moveCursorToEnd | O(1) | O(N) | O(N) |
| insertCharacter | O(N) | O(1) | O(1) |
| deleteCharacter | O(N) | O(1) | O(1) |

# Doubly linked lists

The good news is that this problem is easy to solve. To get around the problem that the links run only in one direction, all you need to do is make the pointers symmetrical. In addition to having a pointer from each cell that indicates the next one, you can also include a pointer to the previous cell. The resulting structure is called a *doubly linked list*.

Each cell in the doubly linked list has two link fields, a *prev* field that points to the previous cell and a *next* field that points to the next one. For reasons that will become clear when you implement the primitive operations, it simplifies the manipulation of the structure if the *prev* field of the dummy cell points to the end of the buffer and the *next* field of the last cell points back to the dummy cell.

If you use this design, the doubly linked representation of the buffer containing looks like this:

![](bbox=[0.303, 0.593, 0.856, 0.723])

There are quite a few pointers in this diagram, which makes it is easy to get confused. On the other hand, the structure has all the information you need to implement each of the fundamental editing operations in constant time. The actual implementation, however, is left as an exercise so that you can refine your understanding of linked lists.