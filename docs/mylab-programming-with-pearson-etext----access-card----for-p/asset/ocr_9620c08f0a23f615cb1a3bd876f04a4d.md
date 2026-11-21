# EXAMPLES

```
cout.put(next_symbol);
cout.put('a');
```

If you wish to use put to output to a file, you use an output-file stream in place of the stream cout. For example, if out_stream is an output stream for a file, then the following will output the character 'Z' to the file connected to out_stream:

```
out_stream.put('Z');
```

Before you can use put with an output-file stream, such as out_stream, your program must first connect the stream to the output file with a call to the member function open.

When using either of these #include directives, your program must also include the following:

```
using namespace std;
```

# The putback Member Function (Optional)

Sometimes your program needs to know the next character in the input stream. However, after reading the next character, it might turn out that you do not want to process that character and so you would like to simply put it back in the input stream. For example, if you want your program to read up to but not including the first blank it encounters in an input stream, then your program must read that first blank in order to know when to stop reading—but then that blank is no longer in the stream. Some other part of your program might need to read and process this blank. There are a number of ways to deal with this sort of situation, but the easiest is to use the member function putback. The function putback is a member of every input stream. It takes one argument of type char and it places the value of that argument back in the input stream. The argument can be any expression that evaluates to a value of type char.

For example, the following code will read characters from the file connected to the input stream fin and write them to the file connected to the output stream fout. The code reads characters up to, but not including, the first blank it encounters.

```
fin.get(next);
while (next != ' ')
{
    fout.put(next);
    fin.get(next);
}
fin.putback(next);
```