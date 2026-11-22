+   (a) Internal
+   (b) External and
+   (c) Total

Note here that i_marks and e_marks are protected so that can be used inside the total class. They can be modified by the class total. So ideally i_marks and e_marks. Try to make use of this and create a new program yourself.

```
/*PROGRAM : DEMO OF HIERARCHICAL INHERITANCE */
#include <iostream.h>
#include <conio.h>
#include <string.h>
class University
{
protected :
    char uname[40];
public :
    University()
    {
        strcpy(uname,"NMIMS University Mumbai");
    }
};
class college1 :public University
{
    char cname[50];
public :
    college1()
    {
        strcpy(cname, "MPSTME Shirpur Campus");
    }
    void show_college1()
    {
        cout <<"College Name := "<<cname<<endl;
        cout <<"Affiliated to :="<<uname<<endl;
    }
};
class college2 :public University
{
    char cname [50];
public :
    college2()
```