```
{
 strcpy(name,"R C Patel");
 }
 void show_college2()
 {
 cout << "College Name = " << cname << endl;
 cout << "Affiliated to :=" << uname << endl;
 }
};
 void main()
 {
 clrscr();
 college1 c1;
 c1.show_college1();
 college2 c2;
 c2.show_college2();
 getch();
 }
```

# OUTPUT :

College Name = -MPSTME Shirpur Campus
Affiliated to = -NMIMS University Mumbai
College Name = -R C Patel
Affiliated to = -NMIMS University Mumbai

![](bbox=[0.26, 0.59, 0.735, 0.755])

Figure 15.28. Output screen of program.

EXPLANATION : The program is so simple. We have university class which has just data member, a char array of 40 characters named uname. This class is inherited by two classes' college1 and college2. The two classes display their name and the university to which they are affiliated.