```
```cpp
void publisher :: get()
{
    cout << "Enter Publisher's Name \\n";
    cin >> name;
}
```
```

```
```cpp
void publisher :: display()
{
    cout << "Publisher's Name = " << name << "\\n";
}
```
```

```
```cpp
class distributor : virtual public publisher
{
protected:
    char dname[20];
public:
    void get();
    void display();
};
```
```

```
```cpp
void distributor :: get()
{
    cout << "Enter Distributor's Name \\n";
    cin >> dname;
}
```
```

```
```cpp
void distributor :: display()
{
    cout << "Distributor's Name = " << dname << "\\n";
}
```
```

```
```cpp
class author : virtual public publisher
{
protected:
    char aname[20];
public:
    void get();
    void display();
};
```
```

```
```cpp
void author :: get()
{
    cout << "Enter Author's Name \\n";
    cin >> aname;
}
```
```

```
```cpp
void author :: display()
{
    cout << "Author's Name = " << aname << "\\n";
}
```
```