```
class DayOfYear
{
public:
    void input();
    void output();

    void set(int new_month, int new_day);
    //Precondition: new_month and new_day form a possible date.
    //Postcondition: The date is reset according to the
    //   arguments.

    int get_month();
    //Returns the month, 1 for January, 2 for February, etc.

    int get_day();
    //Returns the day of the month.

private:
    void DayOfYear::check_date( );
    char first_Letter; //of month
    char second_Letter; //of month
    char third_Letter; //of month
    int day;
};
```

It would then be slightly more difficult to define the member functions, but they could be redefined so that they would behave *exactly* as they did before. For example, the definition of the function `get_month` might start as follows:

```
int DayOfYear::get_month()
{
    if (first_Letter == 'J' && second_Letter == 'a'
        && third_Letter == 'n')
        return 1;
    if (first_Letter == 'F' && second_Letter == 'e'
        && third_Letter == 'b')
        return 2;
    ...
}
```

This approach would be rather tedious, but not difficult.

Also notice that the member functions `DayOfYear::set` and `DayOfYear::input` check to make sure the member variables `month` and `day` are set to legal values. This is done with a call to the member function `DayOfYear::check_date`. If the member variables `month` and `day` were public instead of private, then these member variables could be set to any values, including illegal values. By making the member variables private and manipulating them only via member functions, we can ensure that the member variables are never set to illegal or meaningless values. (In Self-Test Exercise 14 you are asked to redefine the member function `DayOfYear::check_date` so that it does a complete check for illegal dates.)