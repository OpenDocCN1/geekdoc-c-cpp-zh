```
```cpp
{
    cout << "Enter college name and city \n";
    cin >> cname;
    cin >> city;
}
void display()
{
    cout << "College = " << cname << "\n";
    cout << "City = " << city << "\n";
}
```
```

```
```cpp
class dept : public college
{
    protected:
    char dname[20];
    public:
    void get()
    {
        college :: get();
        cout << "Enter Dept name \n";
        cin >> dname;
    }
    void display()
    {
        college::display();
        cout << "Department = " << dname << "\n";
    }
};
```
```

```
```cpp
class teacher : public dept
{
    private:
    char tname[20];
    char qualification[20];
    public:
    void get()
    {
        dept :: get();
        cout << "Enter tname and qualification \n";
        cin >> tname;
        cin >> qualification;
    }
    void display()
    {
        dept :: display();
        cout << "Teacher = " << tname << "\n";
        cout << "Qualification = " << qualification;
    }
};
```
```