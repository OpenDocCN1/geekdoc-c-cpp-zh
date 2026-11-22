```
public :
void input(int x)
{
fx=x;
}
friend void findmax(first,second);
};
class second
{
int sx;
public :
void inputs(int x)
{
sx = x;
}
friend void findmax(first,second);
};
void findmax(first A, second B)
{
if(A.fx>B.sx)
cout<<<A.fx<< "of class first is greater than " <<<B.sx<< "of
class second\n";
else
cout<<<B.sx<< "of class second is greater than" <<<A.fx<< "of
class first\n";
}
void main()
{
first F;
second S;
clrscr();
F.input(40);
S.inputs(70);
findmax(F,S);
getch();
}
```

OUTPUT :
70of class second is greater than40of class first