library <string>. You can use a stream object connected to a text file in place of cin to do input from a file using getline. You cannot use cin and >> to read in a blank character. If you want to read one character at a time, you can use cin.get, which we discussed in Chapter 6. The function cin.get reads values of type char, not of type string, but it can be helpful when handling string input. Display 8.5 contains a program that illustrates both getline and cin.get used for string input. The significance of the function new_line is explained in the Pitfall subsection entitled “?!”

# DISPLAY 8.5 Program Using the Class string (part 1 of 2)

```
//Demonstrates getline and cin.get.
#include <iostream>
#include <string>

void new_line( );

int main( )
{
    using namespace std;
   string first_name, last_name, record_name;
   string motto = "Your records are our records.";
   cout << "Enter your first and last name:\n";
   cin >> first_name>>last_name;
   new_line( );
   record_name = last_name + ", " + first_name;
   cout << "Your name in our records is: ";
   cout << record_name<<endl;
   cout << "Our motto is\n";
   cout << motto <<endl;
   cout << "Please suggest a better (one-line) motto:\n";
   getline(cin, motto);
   cout << "Our new motto will be:\n";
   cout << motto <<endl;
   return 0;
}//Uses iostream:
void new_line( )
{
    using namespace std;
```