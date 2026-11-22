```
{
s[i] = ch;
cin >> ch;
}
```

The statement cout << s; displays the line of text.

Fiddling with strings: We can fiddle with the contents of strings like inserting one string into another, replacing a part one string with another string and erasing the specified number of characters and so on. The above mentioned operations are accomplished with the help of the member functions insert(), replace() and erase() respectively.

# Program 19.6 Fiddling with Strings

```
#include <iostream.h>
#include <string.h>

int main(void)
{
 string s1("abc");
 string s2("pqr");
 string s3("xyz");

 cout << "s1 = " << s1 << "\n";
 cout << "s2 = " << s2 << "\n";
 cout << "s3 = " << s3 << "\n";

 // Inserting s2 into s1 at position 2
 s1.insert(2, s2);
 cout << "s1 after inserting s2 at position 2 = " << s1 << "\n";

 // Removing a part of s1
 s1.erase(2, 3);
 cout << "s1 after removing its three characters from position 2 = "
 " << s1 << "\n";

 // Replacing a part of s2 with s3
 s2.replace(1, 2, s3);
 cout << "s2 After replacing its two characters from position 1 with s3=" <<
 s2 << "\n";

 // Removing a part of s1
 s2.erase(1, 3);
 cout << "s2 after removing its three characters from position 2 = "
 " << s1 << "\n";

 return 0;
}
```