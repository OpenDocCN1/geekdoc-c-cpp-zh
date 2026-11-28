```
13.20 #include <cstdlib>
#include <iostream>
#include <fstream>
#include <cctype> // Needed for toupper
using namespace std;
int main()
{
    cout << "This program allows you to add names and phone\n";
    cout << "numbers to phones.dat.\n";
    fstream namesFile("phones.dat", ios::out|ios::app);
    if (!namesFile){ cout << "Error "; return 1;}
    string name, phone;
    char add;
    do
    {
        cout << "Do you wish to add an entry? ";
        cin >> add;
        cin.ignore();
        if (toupper(add) == 'Y')
        {
            cout << "Name: ";
            getline(cin, name);
            namesFile << name << " ";
            cout << "Phone Number: ";
            getline(cin, phone);
            namesFile << phone << endl;
        }
    } while (toupper(add) == 'Y');
    namesFile.close();
    return 0;
}
```

```
13.21 #include <cstdlib>
#include <iostream>
#include <fstream>
using namespace std;
int main(int argc, char** argv)
{
    fstream data1("data1.txt", ios::in);
    fstream data2("data2.txt", ios::in);
    fstream data3("data3.txt", ios::out);
    if (!data1 || !data2 || !data2)
    {
        cout << "Trouble opening files.";
        return 1;
    }
    for (char ch = data1.get(); ch != EOF; ch = data1.get())
        data3.put(ch);
    data1.close();
}
```