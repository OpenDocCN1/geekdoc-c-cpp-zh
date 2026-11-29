```
58 // output elements till swapped item
59 for (var i = 0; i < index; ++i)
60 {
61 Console.Write($"{values[i]} ");
62 }
63
64 Console.Write($"{values[index]}* "); // indicate swap
65
66 // finish outputting array
67 for (var i = index + 1; i < values.Length; ++i)
68 {
69 Console.Write($"{values[i]} ");
70 }
71
72 Console.Write("\n "); // for alignment
73
74 // indicate amount of pass that is sorted
75 for (var i = 0; i < pass; ++i)
76 {
77 Console.Write("-- ");
78 }
79
80 Console.WriteLine("\n"); // skip a line in output
81 }
82 }
```

| | 12 | 27 | 36 | 28 | 33 | 92 | 11 | 93 | 59 | 62 |
|---|---|---|---|---|---|---|---|---|---|---|
| Unsorted array: | | | | | | | | | | |
| after pass 1: | 12 | 27* | 36 | 28 | 33 | 92 | 11 | 93 | 59 | 62 |
| after pass 2: | 12 | 27 | 36* | 28 | 33 | 92 | 11 | 93 | 59 | 62 |
| after pass 3: | 12 | 27 | 28* | 36 | 33 | 92 | 11 | 93 | 59 | 62 |
| after pass 4: | 12 | 27 | 28 | 33* | 36 | 92 | 11 | 93 | 59 | 62 |
| after pass 5: | 12 | 27 | 28 | 33 | 36 | 92* | 11 | 93 | 59 | 62 |
| after pass 6: | 11* | 12 | 27 | 28 | 33 | 36 | 92 | 93 | 59 | 62 |
| after pass 7: | 11 | 12 | 27 | 28 | 33 | 36 | 92 | 93* | 59 | 62 |
| after pass 8: | 11 | 12 | 27 | 28 | 33 | 36 | 59* | 92 | 93 | 62 |

Fig. 18.5 | Class that creates an array filled with random integers. Provides a method to sort the array with insertion sort. (Part 3 of 4.)