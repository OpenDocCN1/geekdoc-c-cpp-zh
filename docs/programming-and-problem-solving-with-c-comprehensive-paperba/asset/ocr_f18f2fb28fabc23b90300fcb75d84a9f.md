# Problem-Solving Case Study

```
```cpp
Features Decode(char character);
// This function reads in the names of the input file and the
// output file and opens them for processing
void IncrementCounters(Counters& counters, char character);
// This function increments the appropriate character counter.
void PrintTable(Counters counters);
// Table is printed
void InitializeCounters(Counters& counters);
// This function prints the resulting count

int main()
{
  // Prepare files for reading and writing
  ifstream text;
  Counters counters;
  OpenFile(text);
  if (!text)
  {
    cout << "Files did not open successfully." << endl;
    return 1;
  }

  InitializeCounters(counters);
  char character;
  text.get(character); // Input character
  do // Input one character
  { // Process each character
    IncrementCounters(counters, character);
    text.get(character); // Input one character
  } while (text);

  PrintTable(counters);
  text.close();
  return 0;
}

//***************************************************************
Features Decode(char character)
// This function examines the character and returns its type
{
  if (isupper(character))
    return UPPER;
  else if (islower(character))
    return LOWER;
  else if (isdigit(character))
    return DIGIT;
  else
    switch (character)
  {
    case '.':
    case '?':
```
```