```
cout << "Average sentence length: " << fixed << setprecision(2)
     << static_cast<float>(counters.word) / counters.sentence << endl;
}
//////////////////////////////////////////////////////////////
void IncrementCounters(Counters& counters, char character)
// This function examines character and increments the
// appropriate counter.
{
    static bool endOfWord = false;
    switch (Decode(character))
    {
    case UPPER : counters.uppercase++;
                 counters.word++;
                 break; = false;
    case LOWER : counters.lowercase++;
                 endOfWord = false;
                 break;
    case DIGIT : counters.digit++;
                 endOfWord = false;
                 break;
    case EON   : if (endOfWord)
                 {
                     counters.word++;
                     endOfWord = true;
                 }
                 break;
    case EOS   : counters.sentence++;
                 break;
    case IGNORE: counters.ignore++;
                 break;
    }
}
//////////////////////////////////////////////////////////////
void InitializeCounters(Counters& counters)
{
    counters.uppercase = 0;
    counters.lowercase = 0;
    counters.digit = 0;
    counters.word = 0;
    counters.sentence = 0;
    counters.ignore = 0;
}
```

TESTING: Let's take a sample of text, calculate the statistics by hand, and compare the results with the output from the program.

# Input