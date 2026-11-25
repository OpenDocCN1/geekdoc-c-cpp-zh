Now we have the whole line. Why would we want that? A good answer would be “Because we want to do something that can’t be done by >>>” Often, the answer is a poor one: “Because the user typed a whole line.” If that’s the best you can think of, stick to >>>, because once you have the line entered, you usually have to parse it somehow. For example:

```
```cpp
string first_name;
string second_name;
stringstream ss (name);
ss>>first_name; // input Dennis
ss>>second_name; // input Ritchie
```
```

Reading directly into first_name and second_name would have been simpler.

One common reason for wanting to read a whole line is that the definition of whitespace isn’t always appropriate. Sometimes, we want to consider a newline as different from other whitespace characters. For example, a text communication with a game might consider a line a sentence, rather than relying on conventional punctuation:

```
```
go left until you see a picture on the wall to your right
enter the picture and open the door behind it take the bag from there
```
```

In that case, we’d first read a whole line and then extract individual words from that.

```
```cpp
string command;
getline(cin,command); // read the line

stringstream ss (command);
vector<string> words;
for (string s; ss>>s; )
words.push_back(s); // extract the individual words
```
```

On the other hand, had we had a choice, we would most likely have preferred to rely on some proper punctuation rather than a line break.

# ## 11.6 Character classification

Usually, we read integers, floating-point numbers, words, etc. as defined by format conventions. However, we can – and sometimes must – go down a level of abstraction and read individual characters. That’s more work, but when we read individual characters, we have full control over what we are doing. Consider