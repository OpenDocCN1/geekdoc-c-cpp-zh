Listing 27.11 demonstrates some simple stringstream operations.

# Input

# Listing 27.11 Converting an Integer Value into a String Representation and Vice Versa by Using std::stringstream

```
0: #include<fstream>
1: #include<sstream>
2: #include<iostream>
3: using namespace std;
4:
5: int main()
6: {
7:   cout << "Enter an integer: ";
8:   int input = 0;
9:   cin >> input;
10:
11:   stringstream converterStream;
12:   converterStream << input;
13:   string inputAsStr;
14:   converterStream >> inputAsStr;
15:
16:   cout << "Integer Input = " << input << endl;
17:   cout << "String gained from integer = " << inputAsStr << endl;
18:
19:   stringstream anotherStream;
20:   anotherStream << inputAsStr;
21:   int copy = 0;
22:   anotherStream >> copy;
23:
24:   cout << "Integer gained from string, copy = " << copy << endl;
25:
26:   return 0;
27: }
```

# Output

Enter an integer: 45
Integer Input = 45
String gained from integer = 45
Integer gained from string, copy = 45

# Analysis