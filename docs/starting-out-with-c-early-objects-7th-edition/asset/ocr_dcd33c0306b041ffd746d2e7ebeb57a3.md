+   A) a number
+   B) the title character { }
+   C) a data type name
+   D) the name of the class

7.12 True or false: Just as a class can have multiple constructors, it can also have multiple destructors.

7.13 What will the following program display on the screen?

```
```cpp
//filename: Account.java
//Account class with
//instance variables and
//a constructor
class Account
{
private:
String name; // account name
public:
Account( String name ) // constructor
{
this->name = name; // assign name to
// instance variable name
} // end Account constructor
void setName( String name )
{
name = name; // store the name
} // end function setName
String getName()
{
return name;
} // end function getName
}; // end class Account
int main()
{
String nameOfAccount; // string variable
Account myAccount( "" ); // create Account object
cout << "Please enter the account name:" << endl;
getline( cin, nameOfAccount ); // read a line of text
myAccount.setName( nameOfAccount ); // place the
// name in myAccount
cout << "Name in object myAccount is:" << endl;
cout << myAccount.getName() << endl;
return 0; // indicate successful execution
} // end main
```
```

7.14 What will the following program display on the screen?

```
```cpp
//filename: Account.java
//using constructor with
//default arguments
class Package
{
private:
int value;
public:
Package( int v = 0 ) // constructor with default argument
{
value = v;
} // end Package constructor
```
```