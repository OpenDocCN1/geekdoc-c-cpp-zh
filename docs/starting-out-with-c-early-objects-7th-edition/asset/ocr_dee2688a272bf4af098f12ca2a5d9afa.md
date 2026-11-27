# Using Variable File Names

You have already learned how to specify names of files to be opened or created by coding the name as a string literal into your program. For example, to read from a file called demoFile.txt, you would write

```
while not eof(f) do
```

While this is convenient for student programs, real-world applications must require the user to specify the name of the file the user wants to use. To do this, define an array of characters to hold the name of the file, read the name into the array, and then pass the array to the open function:

```
char filename[80];
cin >> filename; // read the name of the file : "
infile.open(filename);
```

You should be aware that the open function of the fstream class expects a C-string object to be a C-string object and will not accept C++ string objects. If you already have the name of the file in a string object, you need to extract the C-string data member function to extract the C-string data from the string object:

```
infile: filename;
string filename;
cout << "Enter the name of the file : ";
getline(cin, filename);
infile.open(filename.c_str());
```

Using a string object as the filename has the disadvantage of requiring an extra step to extract the C-string, but it has the advantage of avoiding possible buffer overflow problems if the name of the file typed by the user is longer than the array can hold.

# How the Program Locates Files

The name of a file being given to a program can be simple, consisting of just the name of the file, as in

```
spells.dat
```