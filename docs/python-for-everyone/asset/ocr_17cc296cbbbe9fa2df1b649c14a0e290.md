| Operation | Description |
|---|---|
| s = set()\ns = set(seq)\ns = {e1, e2, ..., en} | Creates a new set that is either empty, a duplicate copy of sequence seq, or that contains the initial elements provided. |
| len(s) | Returns the number of elements in set s. |
| element in s\nelement not in s | Determines if element is in the set. |
| s.add(element) | Adds a new element to the set. If the element is already in the set, no action is taken. |
| s.discard(element)\ns.remove(element) | Removes an element from the set. If the element is not a member of the set, discard has no effect, but remove will raise an exception. |
| s.clear() | Removes all elements from a set. |
| s.issubset(t) | Returns a Boolean indicating whether set s is a subset of set t. |
| s == t\ns != t | Returns a Boolean indicating whether set s is equal to set t. |
| s.union(t) | Returns a new set that contains all elements in set s and set t. |
| s.intersection(t) | Returns a new set that contains elements that are in both set s and set t. |
| s.difference(t) | Returns a new set that contains elements in s that are not in set t. |

```
ch08/spellcheck.py
1 ##
2 # This program checks which words in a file are not present in a list of
3 # correctly spelled words.
4 #
5 #
6 # Import the split function from the regular expression module.
7 from re import split
8 
9 def main() :
10     # Read the word list and the document.
11     correctlySpelledWords = readwords("words")
12     documentWords = readwords("alice30.txt")
13 
14 # Print all words that are in the document but not the word list.
15 misspellings = documentWords.difference(correctlySpelledWords)
16 for word in sorted(misspellings) :
17     print(word)
18 
19 # Reads all words from a file.
20 ## open a file named the name of the file
21 # Return a set with all lowercased words in the file. Here, a word is a
22 # sequence of upper- and lowercase letters
23 #
```