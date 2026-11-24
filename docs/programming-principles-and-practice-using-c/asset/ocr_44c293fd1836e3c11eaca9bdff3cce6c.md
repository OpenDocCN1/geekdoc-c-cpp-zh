As we have seen (§17.2, §18.5), arrays are useful and necessary for dealing with memory at the lowest possible level and for interfacing with code written in C (§27.1.2, §27.5). Apart from that, vector is preferred because it is easier to use, more flexible, and safer.

# TRY THIS

What does that list of differences mean in real code? For each array of char, vector<char>, list<char>, and string, define one with the value "Hello", pass it to a function as an argument, write out the number of characters in the string passed, try to compare it to "Hello" in that function (to see if you really did pass "Hello"), and compare the argument to "Howdy" to see which would come first in a dictionary. Copy the argument into another variable of the same type.

# TRY THIS

Do the previous Try this for an array of int, vector<int>, and list<int> each with the value (1, 2, 3, 4, 5).

# 20.7.1 insert and erase

The standard library vector is our default choice for a container. It has most of the desired features, so we use alternatives only if we have to. Its main problem is its habit of moving elements when we do list operations (insert() and erase()); that can be costly when we deal with vectors with many elements or vectors of large elements. Don't be too worried about that, though. We have been quite happy reading half a million floating-point values into a vector using push_back() – measurements confirmed that pre-allocation didn't make a noticeable difference. Always measure before making significant changes in the interest of performance; even for experts, guessing about performance is very hard.

As pointed out in §20.6, moving elements also implies a logical constraint: don't hold iterators or pointers to elements of a vector when you do list operations (such as insert(), erase(), and push_back()); if an element moves, your iterator or pointer will point to the wrong element or to no element at all. This is the principal advantage of lists (and maps; see §21.6) over vectors. If you need a collection of large objects or of objects that you point to from many places in a program, consider using a list.

Let's compare insert() and erase() for a vector and a list: First we take an example designed only to illustrate the key points: