transpositions performed on the array during the sort. Once both words have been sorted, the resulting two lists of transpositions will be applied to one copy of the first word as described above. The program will determine the applicability of each transposition will be printed. This strategy is implemented in the following program.

# Program 16-19

```
```cpp
// This program solves the word transformation puzzle.
#include <iostream>
#include <string>
#include <vector>
#include <algorithm>
using namespace std;

// Prototype
void prototype(char str1[], int size, vector<int>& transpositions)
{
int main()
{
    // The two words and a copy of the first word
    char word1[] = "spots";
    char str1copy[] = "spots";
    char str2[] = "stop";

    // These vectors hold the list of transpositions
    vector<int> transpose1;
    vector<int> transpose2;

    // Sort the words
    sort(str1, str1 + sizeof(str1) - 1);
    sort(str2, str2 + sizeof(str2) - 1);

    // Apply the first list of transpositions
    cout << "The first word is: " << str1 << endl;
    cout << "The second word is: " << str2 << endl;
    sort(str1, 4, transpose1);
    sort(str2, 4, reverse(transpose2));

    // Apply the first list of transpositions
    cout << "The transformation steps are: " << endl;
    cout << "exit" << endl;
}
}
```
```