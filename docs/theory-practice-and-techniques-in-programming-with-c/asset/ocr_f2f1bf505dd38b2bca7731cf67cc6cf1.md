```
// objpart.cpp

// widget part as an object
#include <iostream>
using namespace std;
////////////////////////////////////////////////////////////////

class part //define class
{
private:
    int modelNumber;             //ID number of widget
    int partnumber;             //ID number of widget part
    float cost;                 //cost of part
public:
    void setpart(int mn, int pn, float c) //set data
    {
        modelNumber = mn;
        partnumber = pn;
        cost = c;
    }

    void showpart() //display data
    {
        cout << "Model " << modelNumber;
        cout << ", part " << partnumber;
        cout << ", cost $" << cost << endl;
    }
};
////////////////////////////////////////////////////////////////
```