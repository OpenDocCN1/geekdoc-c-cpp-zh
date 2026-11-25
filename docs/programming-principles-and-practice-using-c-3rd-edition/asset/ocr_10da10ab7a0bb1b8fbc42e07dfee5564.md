We can solve the latter problem by using unique_copy() instead of copy(). A unique_copy() simply doesn't copy repeated identical values. For example, using plain copy() the program will take the man bit the dog and produce

```
bit
dog
man
the
the
```

If we used unique_copy(), the program would write

```
bit
dog
man
the
```

AA Where did those newlines come from? Outputting with separators is so common that the ostream_iterator's constructor allows you to (optionally) specify a string to be printed after each value:

```
ostream_iterator<string> oo (os,"\n"); // make output iterator for stream
```

Obviously, a newline is a popular choice for output meant for humans to read, but maybe we prefer spaces as separators? We could write

```
ostream_iterator<string> oo (os, " "); // make output iterator for stream
```

This would give us the output

```
bit dog man the
```

# 20.6.5 Using a set to keep order

There is an even easier way of getting that output; use a set rather than a vector:

```
int main()
{
    string from, to;
    cin >> from >> to; // get source and target file names

    ifstream is (from); // make input stream
    ofstream os (to); // make output stream

    set<string> b (istream_iterator<string>(is), istream_iterator<string>());
    copy(b.begin(), b.end(), ostream_iterator<string>(os, " ")); // copy buffer to output
}
```

CC When we insert values into a set, duplicates are ignored. Furthermore, the elements of a set are kept in order so no sorting is needed. With the right tools, most tasks are easy.