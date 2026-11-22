The file emps.dat is closed and reopened in input mode with the statement fin.open("emps.dat"); and the sorted records are displayed with the statement show_recs(fin);.

# 18.8 Sending Data to a Printer

Most of the operating systems use predefined file names for the printers. The predefined names are PRN or LPT1, LPT2 and LPT3 representing the first, second and the third parallel port respectively. We can use these titles similar to the way we use any other user-defined file name. For example, if we link an output file stream to the file name PRN, any subsequent write operation sends the data to the printer connected to the first parallel port. Programs 18.12 and 18.13 illustrate printing with the printer connected to the port PRN.

| Program 18.12 To Illustrate Sending Output to Printer |

```
#include <fstream.h>
int main(void)
{
ifstream fin("text.dat");
ofstream fout("PRN");
char ch;
while (!fin)
{
fin.get(ch);
fout.put(ch);
}
fin.close();
fout.close();
return 0;
}
```

The contents of the file text.dat are sent to the printer.

| Program 18.13 To Illustrate Sending Output to Printer |

```
#include <fstream.h>
#include "emp.h"
int main(void)
{
ifstream fin("emp.dat");
ofstream fout("PRN");
emp e;
fout << "Employees' Details\n\n";
.
```