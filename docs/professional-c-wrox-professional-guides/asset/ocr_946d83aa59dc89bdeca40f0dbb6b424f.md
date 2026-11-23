```
// Read each citation and store it in the new array.
for (count = 0; count < nNumCitations; count++) {
    string temp;
    getline(istr, temp);
    mCitations[count] = temp;
}
)
)
```

Code snippet from ArticleCitations\\FirstAttempt\\ArticleCitations.cpp

# Testing the ArticleCitations class

Following the advice of Chapter 26, you decide to unit test your ArticleCitations class before proceeding, though for simplicity in this example, the unit test does not use a test framework. The following program asks the user for a filename, constructs an ArticleCitations class with that filename, and passes the object by value to the processCitations() function, which prints out the info using the public accessor methods on the object.

![](bbox=[0.055, 0.405, 0.105, 0.46])

```
#include "ArticleCitations.h"
#include <iostream>
using namespace std;
void processCitations(ArticleCitations cit);
int main()
{
    string fileName;
    while (true)
    {
        cout << "Enter a file name (\*STOP\* to stop) : ";
        cin >> fileName;
        if (fileName == "*STOP*")
        {
            break;
        }
    }
    // Test constructor
    ArticleCitations cit(fileName);
    processCitations(cit);
}
return 0;
void processCitations(ArticleCitations cit)
{
    cout << cit.getArticle() << endl;
    size_t num = cit.getNumCitations();
    for (size_t i = 0; i < num i++) {
        cout << cit.getCitation(i) << endl;
    }
}
```

Code snippet from ArticleCitations\\ArticleCitationsTest.cpp