```
cout << "Output String is: " << c << endl;
else
cout << "Failed to allocate Output String." << endl;
return 0;
}
char* join_strings (char* x, char* y, char* z) {
if (x)
{if (y)
{strepy (x, y);
if (z) streat (x, z);}
else
if (z)
strepy (x, z);
}
return x;
}
```

```
char* get_new_mem (char* m, char* n) {
return new char[strlen (m) + strlen (n) +1];
}
```

Also, in situations where a calling program need only provide a reference to Heap memory as a parameter to a called function, the call can include the usage of the new operator as a parameter, as shown in the following version of main(), which was shown above.

```
int main () {
char* a = "Hello, ";
char* b = "World!";
char* c = join_strings (new char[strlen (m) + strlen (n) +1,
a, b);
if (c)
cout << "Output String is: " << c << endl;
else
cout << "Failed to allocate Output String." << endl;
return 0;
}
```