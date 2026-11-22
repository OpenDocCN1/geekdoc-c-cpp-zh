```
cout << "Burfi has mawa as one of its main ingredient" << endl;
};
class Kajukatli : public Sweet
{
public :
void mawastatus( )
{
cout << "Kajukatli does not have mawa as one of its main ingredient" << endl;
}
};
class Jalebee : public Sweet
{
public :
void mawastatus( )
{
cout << "Jalebee does not have mawa as one of its main ingredient" << endl;
}
};
class Rasgulla : public Sweet
{
public :
void mawastatus ( )
{
cout << "Rasgulla does not have mawa as one of its main ingredient " << endl;
}
};
void main( )
{
clrscr( );
Burfi B;
Kajukatli k;
Jalebee J;
Rasgulla R;
Sweet *ptr[4]={&B,&k,&J,&R};
for(int i=0;i<4;i++)
{
ptr[i]->mawastatus( );
}
getch( );
}
```