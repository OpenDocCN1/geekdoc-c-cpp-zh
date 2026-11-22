```
```cpp
strcpy(str,"Hari");
cout << "Default constructor called\n";
}
string : string(char s [])
{
strcpy(str,s);
cout << "One argument constructor called\n";
}
void string :: show( )
{
cout << "string is" << str << endl;
}
void main( )
{
clrscr( );
string s1;
s1.show( );
s1 = string("Vijay");
s1.show( );
string s2 = string("Manmohan");
s2.show( );
string s3("Ranjana");
s3.show( );
getch( );
}
```
```

# OUTPUT :

Default constructor called
string is Hari
One argument constructor called
string is Vijay
One argument constructor called
string is Manmohan
One argument constructor called
string is Ranjana

# EXPLANATION :

In the case string we have two constructors; one is default and second is one argument constructor. In the execution of statement string s1 default constructor is called which result in printing on the screen.

Default constructor called.

And assign value "Hari" to str of object s1. When the statement s1= string ("Vijay"); executes one argument constructor is called which results in printing on the screen.