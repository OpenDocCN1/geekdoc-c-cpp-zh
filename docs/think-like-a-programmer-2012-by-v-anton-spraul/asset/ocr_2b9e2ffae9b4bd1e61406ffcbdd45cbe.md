As you can see, this is the same basic traversal loop. Inside, I call the find method of the string class 1, which returns the position of its char parameter in the string object, returning the special value npos when the character isn't found.

I use this same basic structure to write the function that removes all the words from my word list that don't match the specified length.

```
void removewordsofWrongLength(list<string> & wordlist,
int acceptablelength)
{
list<string>::iterator iter;
iter = wordlist.begin();
while (iter != wordlist.end()) {
    if (iter->length() != acceptablelength) {
    1 iter = wordlist.erase(iter);
    } else {
    2 iter++;
    }
}
}
```

This function is a good example of how every program you write is an opportunity to deepen your understanding of how programs work. This function was straightforward for me to write because I understood what was happening "under the hood" from previous programs that I had written. This function employs the basic traversal code of the previous functions, but the code gets interesting inside the loop. The erase() method removes an item, specified by an iterator, from a list object. But from our experience implementing the iterator pattern for a linked list in Chapter 7, I know that the iterator is almost certainly a pointer. From our experience with pointers back in Chapter 4, I know that a pointer is useless, and often dangerous, when it's a dangling reference to something that has been deleted. Therefore, I know I need to assign a valid value to iter after this operation. Fortunately, the designers of erase() have anticipated this problem and have the method return a new iterator that points to the item immediately following the one we just erased, so I can assign that value back to iter 2. Also note that I explicitly advance iter 1 only when I have not deleted the current string from the list, because the assignment of the erase() return value effectively advances the iterator. And I don't want to skip any items.

Now, for the tough part: finding the most common pattern of a specified letter in the remaining word list. This is another opportunity to use the divide-and-problem technique. I know one of the subtasks of this operation is determining whether a particular word matches a particular pattern. Remember that a pattern is a list<char>, with each iter representing a position where the letter appears in the word, and that for a word to match a pattern, not only must the letter appear in the specified positions in the word, but the letter must not appear anywhere else in the word. With that thought in mind, I'm going to test a string for a match by traversing it; for each position in the string, if the specified letter appears, I'll make sure