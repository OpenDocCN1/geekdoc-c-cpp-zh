# EXAMPLE

```
```
ifstream fin("text.dat");
```
```

fin is declared to be an object of ifstream type and it is made to represent the file text.dat opened for input purpose only.

**By using the open member function:** The syntax of opening a file for output purpose only using an object of ofstream class and open( ) member function is as follows:

```
```
ofstream_object.open("filename");
```
```

ofstream_object is an object of type ofstream and "filename" is any valid name of a file to be opened for output purpose only.

# EXAMPLE

```
```
Ofstream fout;
```
```

```
```
fout.open("text.dat");
```
```

fout is declared to be an object of ofstream type and it is made to represent the file text.dat opened for output purpose only.

The syntax of opening a file for input purpose only using an object of type ifstream class and the open( ) member function is as follows:

```
```
ifstream_object.open("filename");
```
```

ifstream_object is an object of type ifstream and "filename" is any valid name of a file to be opened for input purpose only.

# EXAMPLE

```
```
ifstream fin;
```
```

```
```
fin.open("text.dat");
```
```

fin is declared to be an object of ifstream type and it is made to represent the file text.dat opened for input purpose only.

If we have to open a file for both input and output operations, we use objects of fstream class. We know that the class fstream is derived from both ifstream and ofstream. As a result, objects of the class can invoke all the member functions of its base classes.

The syntax of opening a file an object of type fstream class and the constructor is as follows:

```
```
fstream fstream_object("filename", mode_of_opening);
```
```

The syntax of opening a file an object of type fstream class and the open( ) member function is as follows:

```
```
fstream_object.open("filename", mode_of_opening);
```
```

Note that here we need to provide one more argument, i.e., mode_of_opening. The list of all the modes of opening a file are provided in Table 18.2.