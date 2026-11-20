```
```cpp
void initialize(int lc, int list[])
{
    int j;
    lc = 0;
    for (j = 0; j < 26; j++)
        list[j] = 0;
} //end initialize
```
```

```
```cpp
void copyText(ifstream& intext, ofstream& outtext, char& ch,
              int list[])
{
    while (ch != '\n')      //process the entire line
    {
        outtext << ch;      //output the character
        characterCount(ch, list);    //call the function
                                //character count
        intext.get(ch);     //read the next character
    }
    outtext << ch;          //output the newline character
} //end copyText
```
```

```
```cpp
void characterCount(char ch, int list[])
{
    int index;
    ch = toupper(ch);       //Step a
    index = static_cast<int>(ch)
            - static_cast<int>('A');  //Step b
    if (0 <= index && index < 26)   //Step c
        list[index]++;
} //end characterCount
```
```

```
```cpp
void writeTotal(ofstream& outtext, int lc, int list[])
{
    int index;
    outtext << endl << endl;
    outtext << "The number of lines = " << lc << endl;
    for (index = 0; index < 26; index++)
        outtext << static_cast<char>(index)
                + static_cast<int>('A'))
                << " count = " << list[index] << endl;
} //end writeTotal
```
```