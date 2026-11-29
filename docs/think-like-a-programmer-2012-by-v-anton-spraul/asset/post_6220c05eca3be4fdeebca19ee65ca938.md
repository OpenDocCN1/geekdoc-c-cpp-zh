
This function is straightforward, so I'll make just a few brief comments. If you've never seen one before, an ifstream object ① is an input stream that works just like cin, except that it reads from a file instead of standard input. If the constructor is unable to open the file (usually this means the file wasn't found), the object will be NULL, something I explicitly check for ②. If the file exists, it's processed in a loop ③ that reads each line of the file into a character array, converts the array to a string object, and adds it to a list. The file of English words I ended up using included words with apostrophes, which aren't legal for our game, so I explicitly exclude them in ④.

Next, I write a function to display all the words in my liststring. This isn't on my required list of operations, and I wouldn't use it in the game (that would only help Player 2, whom I'm trying to cheat, after all), but it's a good way to test whether my readWordFile function is working correctly:

```
void displayList(const list<string> & wordlist) {
①list<string>::const_iterator iter;
iter = wordlist.begin();
while (iter != wordlist.end()) {
cout << iter->c_str() << "\n";
iter++;
}
}
```

This is essentially the same list traversal code introduced in the previous chapter. Note that I have declared the parameter as a const reference ⑥. Because the list may be quite large at the beginning, having a reference parameter reduces the overhead of the function call, while a value parameter would have to copy the entire list. Declaring that reference parameter a const signals that the function won't change the list, which aids the readability of the code. A const list requires a const iterator ⑦. The cout stream can't output a string object, so this method produces the equivalent null-terminated char array using c_str() ⑤.

I use this same basic structure to write a function that counts the words in the list that do not contain a specified letter:

```
int countWordsWithoutLetter(const list<string> & wordlist, char letter) {
list<string>::const_iterator iter;
int count = 0;
iter = wordlist.begin();
while (iter != wordlist.end()) {
⑨if (iter->find(letter) == string::npos) {
count++;
}
iter++;
}
return count;
}
```

As you can see, this is the same basic traversal loop. Inside, I call the find method of the string class ①, which returns the position of its char parameter in the string object, returning the special value npos when the character isn't found.

I use this same basic structure to write the function that removes all the words from my word list that don't match the specified length.

```
void removeWordsOfWrongLength(list<string> & wordlist,
int acceptableLength)
{
list<string>::iterator iter;
iter = wordlist.begin();
while (iter != wordlist.end()) {
    if (iter->length() != acceptableLength) {
    iter = wordlist.erase(iter);
    } else {
    iter++;
    }
}
}
```

This function is a good example of how every program you write is an opportunity to deepen your understanding of how programs work. This function was straightforward for me to write because I understood what was happening "under the hood" from previous programs that I had written. This function employs the basic traversal code of the previous functions, but the code gets interesting inside the loop. The erase() method removes an item, specified by an iterator, from a list object. But from our experience implementing the iterator pattern for a linked list in Chapter 7, I know that the iterator is almost certainly a pointer. From our experience with pointers back in Chapter 4, I know that a pointer is useless, and often dangerous, when it's a dangling reference to something that has been deleted. Therefore, I know I need to assign a valid value to iter after this operation. Fortunately, the designers of erase() have anticipated this problem and have the method return a new iterator that points to the item immediately following the one we just erased, so I can assign that value back to iter ②. Also note that I explicitly advance iter ① only when I have not deleted the current string from the list, because the assignment of the erase() return value effectively advances the iterator. And I don't want to skip any items.

Now, for the tough part: finding the most common pattern of a specified letter in the remaining word list. This is another opportunity to use the divide-and-problem technique. I know one of the subtasks of this operation is determining whether a particular word matches a particular pattern. Remember that a pattern is a list<char>, with each iter representing a position where the letter appears in the word, and that for a word to match a pattern, not only must the letter appear in the specified positions in the word, but the letter must not appear anywhere else in the word. With that thought in mind, I'm going to test a string for a match by traversing it; for each position in the string, if the specified letter appears, I'll make sure that position is in the pattern, and if some other letter appears, I'll make sure that position is not in the pattern.

To make things even simpler, I'll first write a separate function to check whether a particular position number appears in a pattern:

```
bool numberInPattern(const list<int> & pattern, int number) {
  list<int>::const_iterator iter;
  iter = pattern.begin();
  while (iter != pattern.end()) {
    if (*iter == number) {
      return true;
    }
    iter++;
  }
  return false;
}
```

This code is pretty simple to write based on the previous functions. I simply traverse the list, searching for number. Either I find it and return true or I get to the end of the list and return false. Now I can implement the general pattern-matching test:

```
bool matchesPattern(string word, char letter, list<int> pattern) {
  for (int i = 0; i < word.length(); i++) {
    if (word[i] == letter) {
      if (!numberInPattern(pattern, i)) {
        return false;
      }
    } else {
      if (numberInPattern(pattern, i)) {
        return false;
      }
    }
  }
  return true;
}
```

As you can see, this function follows the plan outlined earlier. For each character in the string, if it matches letter, the code checks that the current position is in the pattern. If the character doesn't match letter, the code checks that the position is not in the pattern. If a single position doesn't match the pattern, the word is rejected; otherwise, the end of the word is reached, and the word is accepted.

At this point, it occurs to me that finding the most frequent pattern will be easier if every word in the list contains the specified letter. So I write a quick function to chop out the words without the letter:

```
void removeWordsWithoutLetter(list<string> & wordlist,
                                  char requiredLetter) {
  list<string>::const_iterator iter;
  iter = wordlist.begin();
  while (iter != wordlist.end()) {
    if (iter->find(requiredLetter) == string::npos) {
        iter = wordlist.erase(iter);
    } else {
        iter++;
    }
  }
}
```

This code is just a combination of the ideas used in the previous functions.

Now that I think about it, I'm going to need the opposite function as well, one that chops out all the words that have the specified letter. I'll use this to reduce the candidate word list when the program calls the latest guess a miss:

```
void removeWordsWithLetter(list<string> & wordlist, char forbiddenLetter) {
    list<string>::const_iterator iter;
    iter = wordlist.begin();
    while (iter != wordlist.end()) {
        if (iter->find(forbiddenLetter) != string::npos) {
            iter = wordlist.erase(iter);
        } else {
            iter++;
        }
    }
}
```

Now I'm ready to find the most frequent pattern in the word list for the given letter. I considered a number of approaches and picked the one that I thought I could most easily implement. First, I'll use a call to the function above to remove all the words without the specified letter. Then, I'll take the first word in the list, determine its pattern, and count how many other words in the list have the same pattern. All of these words will be erased from the list as I count them. Then the process will repeat again with whatever word is now at the head of the list and so on until the list is empty. The result looks like this:

```
void mostFreqPatternByLetter(list<string> wordlist, char letter,
    list<int> & maxPattern,
    int & maxPatternCount)
{
    removeWordsWithoutLetter(wordlist, letter);
    maxPatternCount = 0;
    while (wordlist.size() > 0) {
        list<string>::iterator patternBegin = wordlist.begin();
        list<int> currentPattern;
        for (int i = 0; i < pattern->length(); i++) {
            if ((*iter)[i] == letter) {
                currentPattern.push_back(i);
            }
        }
        int currentPatternCount = 1;
        iter = wordlist.erase(iter);
```
