```
{
class TitledEmployee : public SalariedEmployee
{
public:
    TitledEmployee( );
    TitledEmployee(string the_name, string the_title
                   string the_ssn, double the_salary);
    string get_title( ) const;
    void set_title(string the_title);
    void set_name(string the_name);
private:
    string title;
};
//employeeessavitch
```

```
6. namespace employeeessavitch
{
    TitledEmployee::TitledEmployee( )
        : SalariedEmployee( ), title("No title yet")
    {
    } //deliberately empty

    TitledEmployee::TitledEmployee(string the_name,
                                   string the_title,
                                   string the_ssn, double the_salary)
        :SalariedEmployee(the_name,the_ssn,the_salary),
          title(the_title)
    {
    } //deliberately empty

    void TitledEmployee::set_name(string the_name)
    {
        Employee::set_name(title + the_name);
    }
}//employeeessavitch
```

7. No. If you do not define an overloaded assignment operator or a copy constructor for a derived class, then a default assignment operator and a default copy constructor will be defined for the derived class. However, if the class involves pointers, dynamic arrays, or other dynamic data, then it is almost certain that neither the default assignment operator nor the default copy constructor will behave as you want them to.

8. The constructors are called in the following order: first Parent, then Child, and finally Grandchild. The destructors are called in the reverse order: first Grandchild, then Child, and finally Parent.

```
9. //Uses iostream and cstdlib:
void PartFilledArray::add_value(double new_entry)
```