Program 12-9 demonstrates the use of these classes.

# Program 12-9

```
1 // This program illustrates the use of sstream objects.
2 #include <sstream>
3 #include <iostream>
4 #include <string>
5 using namespace std;
6
7 int main()
8 {
9     string str = "John 20 50";     // String to read from
10    const char *cstr = "Amy 30 42"; // Cstring to read from
11    istringstream istr1(str);         // istr1 will read from str
12    istringstream istr2;              // istr2 will read from cstr
13    ostringstream ostr;               // The ostringstream object
14
15    string name;
16    int score1, score2, average_score;
17
18    // Read name and scores and compute average then write to ostr
19    istr1 >> name >> score1 >> score2;
20    average_score = (score1 + score2) / 2;
21    ostr << name << " has average score " << average_score << "\n";
22
23    // Set istr2 to read from the C string and repeat the above
24    istr2.str(cstr);
25    istr2 >> name >> score1 >> score2;
26    average_score = (score1 + score2) / 2;
27    ostr << name << " has average score " << average_score << "\n";
28
29    // Switch to hexadecimal output on ostr
30    ostr << hex;
31
32    // Write Amy's scores in hexadecimal
33    ostr << name << "'s scores in hexadecimal are: " << score1
34         << " and " << score2 << "\n";
35
36    // Extract the string from ostr and print it to the screen
37    cout << ostr.str();
38
39    return 0;
40 }
```

# Program Output

John has average score 35
Amy has average score 36
Amy's scores in hexadecimal are: 1e and 2a

Notice that these classes have the full power of ostream and istream objects, including
the ability to convert numbers to string using different bases such as octal and hexadecimal.
Although these classes are the preferred way to convert between numeric and string forms,