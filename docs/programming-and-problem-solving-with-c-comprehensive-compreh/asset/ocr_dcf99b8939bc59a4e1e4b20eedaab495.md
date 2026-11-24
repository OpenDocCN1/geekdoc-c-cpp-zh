```
int Date::GetMonth() const
{ return month; }

//////////////////////////////////////////////

int Date::GetDay() const
{ return day; }

//////////////////////////////////////////////

int Date::GetYear() const
{ return year; }

//////////////////////////////////////////////

bool Date::operator<(const Date& otherDate) const
{
    if (year < otherDate.year)
        return true;
    else if (year > otherDate.year)
        return false;
    else if (month < otherDate.month)
        return true;
    else if (month > otherDate.month)
        return false;
    else if (day < otherDate.day)
        return true;
    else return false;
}

//////////////////////////////////////////////

bool Date::operator>(const Date& otherDate) const
{
    return otherDate < *this;
}

//////////////////////////////////////////////

bool Date::operator==(const Date& otherDate) const
{
    return (month==otherDate.month) && (day==otherDate.day)
        && (year==otherDate.year);
}

//////////////////////////////////////////////

bool IsLeapYear(int year)
// IsLeapYear returns true if year is a leap year and
// false otherwise
```