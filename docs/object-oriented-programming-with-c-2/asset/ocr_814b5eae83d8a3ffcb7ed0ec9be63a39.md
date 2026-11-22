# Program 18.1. To Create a File of Characters and Read the Characters from the File

```
#include <fstream.h>

int main(void)
{
    ofstream fout;
    char ch;

    fout.open("text.dat");

    cout << "Enter a character and type 'q' to terminate\n";
    cin >> ch;
    while (ch != 'q')
    {
        fout.put(ch);
        cin >> ch;
    }

    fout.close();
    cout << "The contents of the file text" << "\n";

    ifstream fin;
    fin.open("text.dat");
    while (!fin.eof())
    {
        fin.get(ch);
        cout << ch;
    }
    fin.close();

    return 0;
}
```

Input-Output:
Enter a character and type 'q' to terminate
abc...
The contents of the file text
abc...

Explanation
In Program 18.1, fout is declared to be an object of ofstream type and it is to represent the file text. dat to be opened in output mode. The char variable ch is to accept a character one at a time, the content of which is written onto the file. The statement fout.open ("text.dat"); opens the file text.dat in output mode and now, the object fout represents the file and it is used to write characters that are accepted onto the file.

The following segment of code keeps accepting characters and write them onto the file till we type the character 'q':
cin >> ch;
while (ch != 'q')