cout << "Enter a line of input:\n";
cin >> s1 >> s2;
cout << s1 << " " << s2 << "<END OF OUTPUT";

If the dialogue begins as follows, what will be the next line of output?
Enter a line of input:
A string is a joy forever!

+   16. Consider the following code (and assume that it is embedded in a complete and correct program and then run):
+   
+   string s;
+   cout << "Enter a line of input:\n";
+   getline(cin, s);
+   cout << s << "<END OF OUTPUT";
+   
+   If the dialogue begins as follows, what will be the next line of output?
+   Enter a line of input:
+   A string is a joy forever!

# PROGRAMMING TIP More Versions of getline

So far, we have described the following way of using getline:

```
string line;
cout << "Enter a line of input:\n";
getline(cin, line);
```

This version stops reading when it encounters the end-of-line marker '\n'. There is a version that allows you to specify a different character to use as a stopping signal. For example, the following will stop when the first question mark is encountered:

```
string line;
cout << "Enter some input:\n";
getline(cin, line, '?');
```

It makes sense to use getline as if it were a void function, but it actually returns a reference to its first argument, which is cin in the code above. Thus, the following will read a line of text into s1 and a string of nonwhitespace characters into s2:

```
string s1, s2;
getline(cin, s1) >> s2;
```

The invocation getline (cin,s1) returns a reference to cin, so that after the invocation of getline, the next thing to happen is equivalent to

cin >> s2;