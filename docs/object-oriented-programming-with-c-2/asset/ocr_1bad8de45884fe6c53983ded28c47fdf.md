```
{
    college::display() =
    cout << "Department = " << dname << "\n";
}
};
```

```
class education
{
protected:
    char degree[20];
    char university[20];
public:
    void get()
    {
        cout << "Enter degree and university \n";
        cin >> degree;
        cin >> university;
    }
    void display()
    {
        cout << "Degree = " << degree << "\n";
        cout << "University = " << university << "\n";
    }
};
```

```
class teacher : public dept, public education
{
private:
    char tname[20];
public:
    void get()
    {
        dept :: get();
        cout << "Enter tname \n";
        cin >> tname;
    }
    void display()
    {
        dept :: display();
        cout << "Teacher = " << tname ;
    }
};
```

```
int main(void)
{
    teacher t;
```