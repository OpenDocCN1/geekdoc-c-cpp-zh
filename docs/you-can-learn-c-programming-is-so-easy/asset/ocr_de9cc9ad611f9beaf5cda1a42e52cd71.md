```
if (myfile.is_open())
{
  myfile << "This is a line.\n";
  myfile << "This is another line.\n";
  myfile.close();
}
else cout << "Unable to open file";
return 0;
}
```

Data input from a file can also be performed in the same way that we did with cin:

```
[file example.txt]
This is a line.
This is another line.
140
```