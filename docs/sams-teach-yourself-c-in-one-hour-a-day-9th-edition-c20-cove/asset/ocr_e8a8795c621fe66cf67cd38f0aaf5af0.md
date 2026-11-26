```
28: // Erase a range of characters using an overloaded version of era:
29: cout << "Erasing a range between begin() and end(): " << endl;
30: sampleStr.erase(sampleStr.begin(), sampleStr.end());
31:
32: // Verify the length after the erase() operation above
33: if (sampleStr.length() == 0)
34:
35: cout << "The string is empty" << endl;
36:
37: return 0;
38: }
```

# Output

The original sample string is:
Hello String! Wake up to a beautiful day!

Truncating the second sentence:
Hello String!

Erasing character 'S' from the sample string:
Hello String!

Erasing a range between begin() and end():
The string is empty

# Analysis

The listing indicates the three versions of the `erase()` function. One version erases a set of characters when supplied a starting offset and count, as shown in Line 14. Another version erases a specific character, given an iterator that points to it, as shown in Line 24. The final version erases a range of characters, given a couple of iterators that supply the bounds of the range, as shown in Line 30. As the bounds of the range are supplied by `begin()` and `end()` member functions of the `string` class that effectively include all the contents of the string, calling `erase()` on this range clears the string object of its contents. Note that the `string` class also supplies a `clear()` function that effectively clears the internal buffer and resets the `string` object.

# Tip

The iterator declarations in Listing 16.5 using `auto` are wordy:

string::iterator icharS = find(sampleStr.begin(),
sampleStr.end(), 'S');