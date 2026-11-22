```
class B
{
protected :
int num;
public :
void show( )
{
cout <<"show of B";
cout <<"num of B="<<num<<endl;
}
};
class C : public A, public B
{
int num;
public :
C( )
{
A :num=20;
B :num=30;
num=40;
}
void show( )
{
cout <<"Show of C "<<endl;
cout <<"num of C="<<num<<endl;
}
};
void main( )
{
clrscr( );
C o1;
o1.A ::show( );
o1.B ::show( );
o1.show( );
getch( );
}
OUTPUT :
show of A
num of A=20
show of B
```