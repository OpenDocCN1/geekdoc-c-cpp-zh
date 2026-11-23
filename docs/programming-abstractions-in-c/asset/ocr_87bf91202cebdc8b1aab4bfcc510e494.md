# Implementing the buffer operations

Given this design, most of the editor operations are very easy to implement. Each of the four operations that move the cursor can be implemented by assigning a new value to the contents of the cursor field. Moving to the beginning of the buffer, for example, requires nothing more than assigning the value 0 to cursor; moving it to the end is simply a matter of copying the length field into the cursor field. You can see the code for these simple methods in the complete implementation of the EditorBuffer class shown in Figure 13-4.

The only operations in Figure 13-4 that require any additional discussion are the constructor, the destructor, and the insertCharacter and deleteCharacter methods. Because these methods might seem a little tricky, particularly to someone coming upon these implementations for the first time, it is worth including comments in the code that document their operation. The code in Figure 13-4, for example, offers additional documentation for these particular methods in comments labeled “Implementation notes”; the simple methods that implement cursor motion are not documented individually.

The constructor has the responsibility for initializing the instance variables that represent an empty buffer, so the comments for the constructor are a good place to describe those instance variables and what they represent. The destructor is charged with freeing any dynamically allocated storage that was acquired by an object during its lifetime. For the array-based implementation of the EditorBuffer, the only dynamically allocated memory is the array used to hold the text. Thus, the code for the destructor consists of the line

```
delete[] array;
```

which deletes the dynamic array storage assigned to array.

The insertCharacter and deleteCharacter methods are interesting because each of them requires shifting characters in the array, either to make room for a character you want to insert or to close up space left by a deleted character. Suppose, for example, that you want to insert the character X at the cursor position in the buffer containing

```
H   E   L   L   O
```

To do so in the array representation of the buffer, you first need to make sure that there is room in the array. If the length field is equal to the capacity field, there is no more room in the currently allocated array to accommodate the new character. In that case, it is necessary to expand the array capacity in precisely the same way that the CharStack implementation does in Chapter 12.