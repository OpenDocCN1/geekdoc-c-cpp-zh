Do the previous exercise again, but this time read into a `std::string` rather than to memory you put on the free store (`string` knows how to use the free store for you).

Which way does the stack grow: up (toward higher addresses) or down (toward lower addresses)? Which way does the free store initially grow (that is, before you use `delete`)? Write a program to determine the answers.

Look at your solution to exercise 6. Is there any way that input could get the array to overflow; that is, is there any way you could enter more characters than you allocated space for (a serious error)? Does anything reasonable happen if you try to enter more characters than you allocated?

Complete the “list of gods” example from §15.7 and run it.

Why did we define two versions of `find()` in §15.8?

Modify the `Link` class from §15.7 to hold a value of a `struct God`. `struct God` should have members of type `string`: name, mythology, vehicle, and weapon. For example, `God("Zeus", "Greek", "", "lightning")` and `God("Odin", "Norse", "Eight-legged flying horse called Sleipner", "Spear called Gungnir")`. Write a `print_all()` function that lists gods with their attributes one per line. Add a member function `add_ordered()` that places its new element in its correct lexicographical position. Using the `Link`s with the values of type `God`, make a list of gods from three mythologies; then move the elements (gods) from that list to three lexicographically ordered lists – one for each mythology.

Modify the “list of gods” example from §15.7 not to leak memory.

Could the “list of gods” example from §15.7 have been written using a singly-linked list; that is, could we have left the `prev` member out of `Link`? Why might we want to do that? For what kind of examples would it make sense to use a singly-linked list? Re-implement that example using only a singly-linked list.

Look up (e.g., on the Web) `skip list` and implement that kind of list. This is not an easy exercise.

# Postscript

Why bother with messy low-level stuff like pointers and free store when we can simply use `vector`? Well, one answer is that someone has to design and implement `vector` and similar abstractions, and it’s generally useful to know how that’s done. There are programming languages that dodge the problems with low-level programming. Basically, programmers of such languages delegate the tasks that involve direct access to hardware to C++ programmers (and programmers of other languages suitable for low-level programming). Our favorite reason, however, is simply that you can’t really claim to understand computers and programming until you have seen how software meets hardware. People who don’t know about pointers, memory addresses, and other basic low-level facilities often have the strangest ideas of how their programming language facilities work; such wrong ideas can lead to code that’s “interestingly poor” (i.e., slow and/or unmaintainable).