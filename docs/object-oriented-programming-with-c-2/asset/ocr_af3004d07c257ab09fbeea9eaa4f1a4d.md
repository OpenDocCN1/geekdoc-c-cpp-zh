```
{
    cout << "Enter accno, name and roi \n";
    cin >> accno >> name >> roi;
}
```

```
void display()
{
    cout << "Account Number = " << accno << "\n";
    cout << "name = " << name << "\n";
    cout << "Rate of Interest = " << roi << "\n";
}
```

```
class cur_acc : public account
{
    private:
        float odlimit;
    public:
        void get()
        {
            cout << "Enter accno, name and odlimit \n";
            cin >> accno >> name >> odlimit;
        }
        void display()
        {
            cout << "Account Number = " << accno << "\n";
            cout << "name = " << name << "\n";
            cout << "OD Limit = " << odlimit << "\n";
        }
};
```

```
int main(void)
{
    account *ap;
    sb_account sb;
    cur_account ca;
    ap = &sb;
    cout << "type of object pointed to by ap = " << typeid(*ap).name()
    ap = &ca;
    cout << "type of object pointed to by ap = " << typeid(*ap).name()
    return 0;
}
```