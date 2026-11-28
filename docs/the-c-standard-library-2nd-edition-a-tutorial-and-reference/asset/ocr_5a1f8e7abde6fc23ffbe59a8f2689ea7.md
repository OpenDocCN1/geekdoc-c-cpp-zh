```
int main()
{
    auto t1 = parseName("Nicolai M. Josuttis");
    cout << "firstname: " << get<0>(t1) << endl;
    cout << "middile: " << get<1>(t1) << endl;
    cout << "lastname: " << get<2>(t1) << endl;
    auto t2 = parseName("Nico Josuttis");
    cout << "firstname: " << get<0>(t2) << endl;
    cout << "middile: " << get<1>(t2) << endl;
    cout << "lastname: " << get<2>(t2) << endl;
}
```

Before C++11, you had to implement

```
istringstream is(name);
```

```
is >> s1 >> s2 >> s3;
```

instead of

```
istringstream(name) >> s1 >> s2 >> s3;
```

In addition, string streams now have move and swap semantics, providing a move constructor, a move assignment operator, and swap(). So, you can pass a string stream as an argument or return a string stream from a function.

# ## 15.10.3 char* Stream Classes

The char* stream classes are retained only for backward compatibility. Their interface is error prone, and the classes are rarely used correctly. However, they are still in use and thus are described briefly here. Note that the standard version described here has slightly modified the old interface.

In this subsection, the term character sequence will be used instead of string because the character sequence maintained by the char* stream classes is not always terminated with the (terminating) null character and thus is not really a string.

+   - The char* stream classes are defined only for the character type char. They include
+   - The class istringstream for reading from character sequences (input string stream)
+   - The class ostringstream for writing to character sequences (output string stream)
+   - The class strstream for reading from and writing to character sequences
+   - The class strstreambuf used as a stream buffer for char* streams

The char* stream classes are defined in a header file <strstream>.

An istrstream can be initialized with a character sequence (of type char*) that is either terminated with the (terminating) null character 0 or for which the number of characters is passed as the argument. A typical use is the reading and processing of whole lines: