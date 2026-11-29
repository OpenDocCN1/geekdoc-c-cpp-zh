that position is in the pattern, and if some other letter appears, I'll make sure that position is not in the pattern.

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
                                  char requiredletter) {
  list<string>::const_iterator iter;
  iter = wordlist.begin();
```