+   32. a. 2.0 1.1 2.3
+   b. 2.0 3.0 2.3
+   c. 2.0 3.0 4.0

33. One set of functions follows:

```
void func(double x)
{
    double y = 1.1;
    double z = 2.3;
    cout << x << " " << y << " " << z << endl;
}
```

```
void func(double x, double y)
{
    double z = 2.3;
    cout << x << " " << y << " " << z << endl;
}
```

```
void func(double x, double y, double z)
{
    cout << x << " " << y << " " << z << endl;
}
```

34. It would evaluate to false. Your program must attempt to read one more character (beyond the last character) before it changes to true.

```
void text_to_screen(ifstream& file_stream)
{
    char next;
    file_stream.get(next);
    while ( ! file_stream.eof( ) )
    {
        cout << next;
        file_stream.get(next);
    }
}
```

If you prefer, you can use cout.put(next); instead of cout << next;

36. The complete dialogue is as follows:

```
Enter a line of input:
I'll see you at 10:30 AM.
I'll see you at 1 <END OF OUTPUT
```

```
cout << "Enter a line of input:\n";
char next;
do
{
    cin.get(next);
    if (!isupper(next))
        cout << next;
} while (next != '\n');
```