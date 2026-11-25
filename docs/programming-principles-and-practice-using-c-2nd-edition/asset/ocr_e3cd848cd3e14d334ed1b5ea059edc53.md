```
// compute median temperature:
sort(temps);    // sort temperatures
cout << "Median temperature: " << temps[temps.size()/2] << "\n";
```

We will explain the standard library algorithms much later (Chapter 20). Once the temperatures are sorted, it's easy to find the median: we just pick the middle element, the one with index temps.size()/2. If you feel like being picky (and if you do, you are starting to think like a programmer), you could observe that the value we found may not be a median according to the definition we offered above. Exercise 2 at the end of this chapter is designed to solve that little problem.

# 4.6.4 A text example

We didn't present the temperature example because we were particularly interested in temperatures. Many people – such as meteorologists, agronomists, and oceanographers – are very interested in temperature data and values based on it, such as means and medians. However, we are not. From a programmer's point of view, what's interesting about this example is its generality: the vector and the simple operations on it can be used in a huge range of applications. It is fair to say that whatever you are interested in, if you need to analyze data, you'll use vector (or a similar data structure; see Chapter 21). As an example, let's build a simple dictionary:

```
// simple dictionary: list of sorted words
int main()
{
    vector<string> words;
    for(string temp; cin>>temp; )     // read whitespace-separated words
        words.push_back(temp);        // put into vector
    cout << "Number of words: " << words.size() << "\n";
    sort(words);                      // sort the words
    for (int i = 0; i<words.size(); ++i)
        if (i==0 || words[i-1]!=words[i]) // is this a new word
            cout << words[i] << "\n";
}
```

If we feed some words to this program, it will write them out in order without repeating a word. For example, given

a man a plan a canal panama