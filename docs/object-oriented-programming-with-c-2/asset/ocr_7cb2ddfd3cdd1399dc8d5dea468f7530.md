```
is equivalent to
if (!fin.eof())
{
    statements
}
and
while(fin)
{
    statements
}
is equivalent to
while (!fin.eof())
{
    statements
}
```

# 18.6 Text Files

We know that a text file consists of a group of ASCII values. The data in a text file are organized into lines with new-line characters as the terminators. We will now discuss input and output operations facility for text files.

# 18.6.1 Character I/O - put(), get() Member Functions

The put() member function belongs to the class ofstream and it is to write a character onto a text file. The syntax of its usage is as follows:

```
ofstream_object.put(ch);
```

ch is a character constant or char variable. The function writes ch onto the file represented by ofstream_object.

```
char ch = 'a';
ofstream fout("text.dat");
fout.put(ch);
```

writes the character stored in ch onto the file represented by the object fout, i.e., text.dat.

The get() member function belongs to the class ifstream and it is to read a character from a file into a char variable. The syntax of its usage is as follows:

```
ifstream_object.get(ch);
```

ch is a variable of char type. The function reads a character from the file represented by the ifstream_object into the variable ch.

```
char ch;
ifstream fin("text.dat");
fin.get(ch);
```

reads a character into the variable ch at the current byte position from the file represented by the object fin, i.e., text.dat.