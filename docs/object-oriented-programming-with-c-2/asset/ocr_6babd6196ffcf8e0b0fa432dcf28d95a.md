# Program 18.11 Sorting A List of Employees

```
#include <fstream.h>

class emp
{
    public:
    int empno;
    char name[20];
    float salary;

    public:
    void get();
    void display();
};

void emp :: get()
{
    cin >> empno >> name >> salary;
}

void emp :: display()
{
    cout << empno << name << salary << "\n";
}

void show_recs(ifstream&);
int no_of_recs(ifstream&);

int main(void)
{
    ifstream fin;
    ofstream fout;
    emp *ep, e, t;
    int position, i, j, nor;

    fin.open("emp.dat");
    cout << "\n Unsorted List of Employees \n";
    show_recs(fin);
    nor = no_of_recs(fin);
    ep = new emp[nor];

    i = 0;
    fin.seekg(0); // Move the file pointer to the beginning
    while (fin.read((char*)&e, sizeof(e)))
    {
        ep[i] = e;
        i++;
    }
}
```