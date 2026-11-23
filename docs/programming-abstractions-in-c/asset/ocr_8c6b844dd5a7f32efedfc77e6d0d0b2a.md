20. When you wrote the `FindAreaCode` program for the previous exercise, it is likely that you generated the list of area codes for state by looping through the entire map and printing out any area codes that mapped to that state. Although this strategy is fine for small maps like the area code example, efficiency might become an issue in working with much larger collections of data. This strategy also feels uncomfortably asymmetric. When you want to translate an area code to a state name, you ask the map and it gives you the answer immediately; translating in the opposite direction requires a lot more work.

What you would like to do is *invert* the map so that you could perform lookup operations in either direction. You can't, however, declare the inverted map as a `Map<string,int>`, because there is often more than one area code associated with a state. An `int` can't hold all the necessary information. A better strategy is to make the inverted map a `Map<string, Vector<int>>` that maps each state name to a vector of the area codes that serve that state. Rewrite the `FindAreaCode` program so that it creates an inverted map after reading in the data file and then uses that map to list the area codes for a state.

21. In May of 1844, Samuel F. B. Morse sent the message “What hath God wrought!” by telegraph from Washington to Baltimore, heralding the beginning of the age of electronic communication. To make it possible to communicate information using only the presence or absence of a single tone, Morse designed a coding system in which letters and other symbols are represented as coded sequences of short and long tones, traditionally called *dots* and *dashes*. In Morse code, the 26 letters of the alphabet are represented by the codes shown in Figure 5-15.

**FIGURE 5-14 Morse code**

| A | ·— | H | ···· | O | ——— | V | ···— |
|---|---|---|---|---|---|---|---|
| B | —··· | I | ·· | P | ·—·— | W | ·—— |
| C | —·—· | J | ·——— | Q | —·—· | X | —··— |
| D | —·· | K | —·— | R | ·—· | Y | —·—— |
| E | · | L | ·—·· | S | ··· | Z | ——·· |
| F | ··—· | M | —— | T | — | | |
| G | ——· | N | —· | U | ··— | | |