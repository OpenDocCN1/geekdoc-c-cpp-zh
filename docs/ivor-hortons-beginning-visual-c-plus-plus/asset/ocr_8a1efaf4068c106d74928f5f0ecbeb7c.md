```
String^ sentence(L"Hide, the cow's outside.");
int ePosition(sentence->IndexOf(L'e')); // Returns 3
int thePosition(sentence->IndexOf(L"the")); // Returns 6
```

The first search is for the letter 'e' and the second is for the word "the". The values returned by the IndexOf() function are indicated in the comments.

More typically, you will want to find all occurrences of a given character or substring. Another version of the IndexOf() function is designed to be used repeatedly, to enable you to do that. In this case, you supply a second argument specifying the index position where the search is to start. Here's an example of how you might use the function in this way:

```
String^ words(L"wool wool sheep sheep wool wool wool");
String^ word(L"wool");
int index(0);
int count(0);
while (index = words->IndexOf(word, index)) > 0)
{
    index += word->Length;
    ++count;
}
Console::WriteLine(L"'{0}' was found {1} times in:\n{2}*, word, count, words);
```

This fragment counts the number of occurrences of "wool" in the words string. The search operation appears in the while loop condition, and the result is stored in index. The loop continues as long as index is non-negative; when IndexOf() returns -1 the loop ends. Within the loop body, the value of index is incremented by the length of word, which moves the index position to the character following the instance of word that was found, ready for the search on the next iteration. The count variable is incremented within the loop, so when the loop ends it has accumulated the total number of occurrences of word in words. Executing the fragment results in the following output:

```
'wool' was found 5 times in:
wool wool sheep sheep wool wool wool
```

The LastIndexOf() function is similar to the IndexOf() function except that it searches backwards through the string from the end or from a specified index position. Here's how the operation performed by the previous fragment could be performed using the LastIndexOf() function:

```
int index(words->Length - 1);
int count(0);
while (index >= 0 && (index = words->LastIndexOf(word, index)) >= 0)
{
    --index;
    ++count;
}
```

With the word and words strings the same as before, this fragment produces the same output. Because LastIndexOf() searches backwards, the starting index is the last character in the string, which is words->Length-1. When an occurrence of word is found, you must now decrement index