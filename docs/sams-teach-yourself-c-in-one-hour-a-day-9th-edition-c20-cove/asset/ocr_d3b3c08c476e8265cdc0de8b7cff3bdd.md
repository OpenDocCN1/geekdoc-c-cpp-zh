```
cin >> index;

if(index < (vecData.size()))
{
    cout<<"Element ["<<index<<"] = "<<vecData[index];
    cout << endl;
}
else if(chUserChoice == '3')
{
    cout << "The contents of the vector are: ";
    for(size_t index = 0; index < vecData.size(); ++ index)
    {
        cout << vecData[index] << ' ';
    }
    cout << endl;
}

return 0;
}
```

2. There are many possible solutions. The simplest one is to use the std::find() algorithm:

```
auto elementFound = std::find(vecData.begin(),
             vecData.end(), value);
if(elementFound != vecData.end())
{
    cout << "Element found!" << endl;
}
```

# 3. Here is a possible solution:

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
```