| Method | What it Does |
| :--- | :--- |
| append() | Adds an item to the end of the list. |
| clear() | Removes all items from the list, leaving it empty. |
| copy() | Makes a copy of a list. |
| count() | Counts how many times an element appears in a list. |
| extend() | Appends the items from one list to the end of another list. |
| index() | Returns the index number (position) of an element within a list. |
| insert() | Inserts an item into the list at a specific position. |
| pop() | Removes an element from the list, and provides a copy of that item that you can store in a variable. |
| remove() | Removes one item from the list. |
| reverse() | Reverses the order of items in the list. |
| sort() | Sorts the list in ascending order. Put reverse=True inside the parentheses to sort in descending order. |

# # What's a Tuple and Who Cares?

In addition to lists, Python supports a data structure known as a _tuple_. Some people pronounce that like two–pull. Some people pronounce it like _tuple_ (rhymes with _couple_). But it's not spelled _tuple_ or _couple_ so our best guess is that it's pronounced like _two-pull_. (Heck, for all we know, there may not even be a “correct” way to pronounce it. This probably doesn't stop people from arguing about the “correct” pronunciation at length, though.)

Anyway, despite the oddball name, a tuple is just an immutable list (like that tells you a lot). In other words, a tuple is a list, but after it's defined you can't change it. So why would you want to put immutable, unchangeable data in an app? Consider Amazon. If we could go into Amazon and change things at will, everything would cost a penny and we'd all have housefuls of Amazon stuff that cost a penny, rather than housefuls of Amazon stuff that cost more than a penny.