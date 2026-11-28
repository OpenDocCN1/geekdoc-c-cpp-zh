```
```cpp
fstream file("info.dat");
if (!file)
{
    cout << "Could not open file.\n";
}
```
```

```
```cpp
fstream dataFile("info.dat", ios::in | ios::binary);
int x = 5;
dataFile << x;
```
```

```
```cpp
fstream dataFile("info.dat", ios::in);
int x;
while (dataFile.eof())
{
    dataFile >> x;
    cout << x << endl;
}
```
```

```
```cpp
fstream dataFile("info.dat", ios::in);
char line[81];
dataFile.get(line);
```
```

```
```cpp
fstream dataFile("info.dat", ios::in);
char stuff[81];
dataFile.get(stuff);
```
```

```
```cpp
fstream dataFile("info.dat", ios::in);
char stuff[81] = "abcdefghijklmnopqrstuvwxyz";
dataFile.put(stuff);
```
```

```
```cpp
fstream dataFile("info.dat", ios::out);
struct Date
{
    int month;
    int day;
    int year;
};
Date dt = { 4, 2, 98 };
dataFile.write(&dt, sizeof(int));
```
```

```
```cpp
fstream inFile("info.dat", ios::in);
int x;
inFile.seekp(5);
inFile >> x;
```
```

# Soft Skills

44. Learning to look beyond the symptoms of a problem to identify the root cause is an important skill. Bugs in a program are sometimes the result of careless mistakes, but at other times, they reflect a fundamental misunderstanding of some concept.

Suppose that a friend has been trying to determine why his file processing program is not working correctly. You notice that he is passing file objects to functions by value. In addition to simply telling your friend that file parameters need to be passed by reference, what can you tell him that will help him understand why files need to be passed by reference?

Suppose now that you need to demonstrate this bug to other people. Bugs usually occur in the context of a larger program, which can make it difficult for a person unfamiliar with the program to understand what is happening. Write a program that is as short as possible but still has the file-passing bug.