stream_object can be either of ifstream or ofstream or fstream type. The function does not require any argument.

# EXAMPLE

```
ifstream fin("text.dat");
fin.close();
```

closes the file text.dat represented by the stream object fin.

```
ofstream fout("text.dat");
fout.close();
```

closes the file text.dat represented by the stream object fout.

# 18.5 Detecting End of a File

While reading the contents of a file, care has to be taken to see to it that the operation does not cross the end of the file. The ios class provides a member function by name eof(), which helps in detecting the end of a file. Once the end of a file is detected with the use of the eof() member function, we can stop reading further.

The prototype of the function is as follows:

```
int eof();
```

The function returns a non-zero value on reaching the end of the file. Otherwise, it returns zero.

Since it is a member function, it should be invoked with an object of the input file stream classes (ifstream or fstream). Since the function returns true or false kind of values, the function call would be in the form of a test-expression. The syntax of its usage is as follows:

```
if (fin.eof())
{
 statements
}
```

This is to execute the block of statements on reaching the end of the file represented by the object fin.

or

```
while(!fin.eof())
{
 statements
}
```

This is to execute the statements in the body of the loop as long as the end of the file represented by the object fin is not reached. On reaching the end of the file, the loop is terminated and the control is transferred to the statement, which follows the closing brace of the loop. This is used normally while reading the contents of a file.

We can even use the file stream object alone as a test-expression. The object evaluates to zero on reaching the end of the file. Otherwise it evaluates to a non-zero value. This property can also be used to check the end of a file.

```
if(fin)
{
 statements
}
```