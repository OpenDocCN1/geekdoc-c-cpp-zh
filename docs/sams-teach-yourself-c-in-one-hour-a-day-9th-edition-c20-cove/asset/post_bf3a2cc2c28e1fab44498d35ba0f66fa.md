
is, be customized for) every container type possible.

- 5. hash_set is not a C++ Standard-compliant container. So, you should not use it in any application that has portability listed as one of its requirements. Use std::unordered_set instead.

## Answers for Lesson 16

### Quiz

- 1. std::basic_string <T>

- 2. Copy the two strings into two string objects. Convert each copied string into either lowercase or uppercase. Return the result of comparison of the converted copied strings.

### Exercises

- 1. The program needs to use std::reverse():

```
#include <string>
#include <iostream>
#include <algorithm>

int main()
{
    using namespace std;

    cout << "Please enter a word for palindrome-check:" << endl;
    string strInput;
    cin >> strInput;

    string strCopy(strInput);
    reverse(strCopy.begin(), strCopy.end());

    if(strCopy == strInput)
    {
        cout << strInput << " is a palindrome!" << endl;
    }
    else
    {
        cout << strInput << " is not a palindrome." << endl;
    }

    return 0;
}
```

- 2. Use std::find():

```
#include <string>
#include <iostream>
using namespace std;

// Find the number of character 'chToFind' in string "strinput"
int GetNumCharacters(string& strInput, char chToFind)
{
    int nNumCharactersFound = 0;

    size_t nCharOffset = strInput.find(chToFind);
    while(nCharOffset != string::npos)
    {
        ++nNumCharactersFound;
        nCharOffset = strInput.find(chToFind, nCharOffset + 1);
    }

    return nNumCharactersFound;
}

int main()
{
    cout << "Please enter a string:" << endl << ">";

    string strInput;
    getline(cin, strInput);

    int nNumVowels = GetNumCharacters(strInput, 'a');
    nNumVowels += GetNumCharacters(strInput, 'e');
    nNumVowels += GetNumCharacters(strInput, 'i');
    nNumVowels += GetNumCharacters(strInput, 'o');
    nNumVowels += GetNumCharacters(strInput, 'u');

    // DIY: handle capitals too...

    cout << "The number of vowels in that sentence is:" << nNumVowels;
    return 0;
}
```

- 3. Use the function `toupper()`:

```
#include <string>
#include <iostream>
#include <algorithm>

int main()
{
    using namespace std;

    cout << "Please enter a string for case-conversion:" << endl;
    cout << ">";

    string strInput;
    getline(cin, strInput);
    cout << endl;

    for(size_t nCharIndex = 0
        ; nCharIndex < strInput.length()
        ; nCharIndex += 2)
        strInput[nCharIndex] = toupper(strInput[nCharIndex]);

    cout << "The string converted to upper case is: " << endl;
    cout << strInput << endl << endl;

    return 0;
}
```

- 4. This can be simply programmed as

```
#include <string>
#include <iostream>

int main()
{
    using namespace std;

    const string str1 = "I";
    const string str2 = "Love";
    const string str3 = "STL";
    const string str4 = "String.";

    string strResult = str1 + " " + str2 + " " + str3 + " " + str4;

    cout << "The sentence reads:" << endl;
    cout << strResult;

    return 0;
}
```

- 5. Use std::string::find():

```
#include <iostream>
#include <string>

int main()
{
    using namespace std;
    string sampleStr("Good day String! Today is beautiful!");
    cout << "Sample string is: " << sampleStr << endl;
    cout << "Locating all instances of character 'a'" << endl;
    auto charPos = sampleStr.find('a', 0);
    while(charPos != string::npos)
    {
        cout << "\"" << 'a' << "\" found";
        cout << " at position: " << charPos << endl;
        // Make the 'find' function search forward from the next character
        size_t charSearchPos = charPos + 1;
        charPos = sampleStr.find('a', charSearchPos);
    }
    return 0;
}
```

### Output

```
Sample string is: Good day String! Today is beautiful!
Locating all instances of character 'a'
'a' found at position: 6
'a' found at position: 20
'a' found at position: 28
```

## Answers for Lesson 17

### Quiz

- 1. No, they can't. Elements can only be added at the back (that is, the end) of a vector sequence in constant time. Insertion at the beginning or the middle of a vector is a linear-time activity.
- 2. 10. At the 11th insertion, you trigger a reallocation.
- 3. Deletes the last element; that is, removes the element at the back.
- 4. Type Mammal.
- 5. Via the subscript operator ([]) or the method at().
- 6. Random-access iterator.

### Exercises

- 1. One solution is

```
#include <vector>
#include <iostream>

using namespace std;

char DisplayOptions()
{
    cout << "What would you like to do?" << endl;
    cout << "Select 1: To enter an integer" << endl;
    cout << "Select 2: Query a value given an index" << endl;
    cout << "Select 3: To display the vector" << endl;
    cout << "Select 4: To quit!" << endl << " ";

    char ch;
    cin >> ch;

    return ch;
}

int main()
{
    vector<int> vecData;

    char chUserChoice = '\0';
    while((chUserChoice = DisplayOptions()) != '4')
    {
        if(chUserChoice == '1')
        {
            cout << "Please enter an integer to be inserted: ";
            int dataInput = 0;
            cin >> dataInput;

            vecData.push_back(dataInput);
        }
        else if(chUserChoice == '2')
        {
            cout << "Please enter an index between 0 and ";
            cout << (vecData.size() - 1) << " ";
            size_t index = 0;
            cin >> index;

            if(index < (vecData.size()))
            {
                cout << "Element [" << index << "] = " << vecData[index];
                cout << endl;
            }
        }
        else if(chUserChoice == '3')
        {
            cout << "The contents of the vector are: ";
            for(size_t index = 0; index < vecData.size(); ++index)
            {
                cout << vecData[index] << ' ';
            }
            cout << endl;
        }
    }
    return 0;
}
```

- 2. There are many possible solutions. The simplest one is to use the std::find() algorithm:

```
auto elementFound = std::find(vecData.begin(),
             vecData.end(), value);
if(elementFound != vecData.end())
{
    cout << "Element found!" << endl;
}
```

- 3. Here is a possible solution:

```
#include <vector>
#include <iostream>
#include <string>
#include <sstream>

using namespace std;

char DisplayOptions()
{
    cout << "What would you like to do?" << endl;
    cout << "Select 1: To enter length & breadth " << endl;
    cout << "Select 2: Query a value given an index" << endl;
    cout << "Select 3: To display dimensions of all packages" << endl;
    cout << "Select 4: To quit!" << endl << "> ";

    char ch;
    cin >> ch;

    return ch;
}

class Dimensions
{
    int length, breadth;
    string strOut;
public:
    Dimensions(int inL, int inB) : length(inL), breadth(inB) {
    operator const char*()
    {
        stringstream os;
        os << "Length: " << length << ", Breadth: " << breadth << endl;
        strOut = os.str();
        return strOut.c_str();
    }
};

int main()
{
    vector<Dimensions> vecData;

    char chUserChoice = '\0';
    while((chUserChoice = DisplayOptions()) != '4')
    {
        if(chUserChoice == '1')
        {
            cout << "Please enter length and breadth: " << endl;
            int length = 0, breadth = 0;
            cin >> length;
            cin >> breadth;

            vecData.push_back(Dimensions(length, breadth));
        }
        else if(chUserChoice == '2')
        {
            cout << "Please enter an index between 0 and ";
            cout << (vecData.size() - 1) << ": ";
            size_t index = 0;
            cin >> index;

            if(index < (vecData.size()))
            {
                cout << "Element [" << index << "] = " << vecData[index];
                cout << endl;
            }
        }
        else if(chUserChoice == '3')
        {
            cout << "The contents of the vector are: ";
            for(size_t index = 0; index < vecData.size(); ++index)
                cout << vecData[index] << ' ';
            cout << endl;
        }
    }
    return 0;
}
```

Note the use of vector to store instances of the class Dimensions. Also note how Dimensions implements the operator const char* so that std::cout can directly work on instances of it.

- 4. List initializations, introduced in 2011, make the code compact:

```
#include <deque>
#include <string>
#include <iostream>
using namespace std;

template<typename T>
void DisplayDeque(deque<T> inDQ)
{
    for(auto element = inDQ.cbegin();
        element != inDQ.cend();
        ++element)
        cout << *element << endl;
}

int main()
{
    deque<string> strDq{ "Hello", "Containers are cool", "C++ is evolving" };
    DisplayDeque(strDq);

    return 0;
}
```
