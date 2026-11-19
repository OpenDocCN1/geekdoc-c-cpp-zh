```
DayType day;
public:
Days() { day = Sun; } // constructor without parameter
Days(DayType d) { day = d; } // constructor with a parameter
DayType getDay(void) { return day; }
void setDay(DayType d) { if (d >= Sun && d <= Sat) this->day = d; }
void display() {
    switch (day) {
    case Sun: cout << "Sun" << endl; break;
    case Mon: cout << "Mon" << endl; break;
    case Tue: cout << "Tue" << endl; break;
    case Wed: cout << "Wed" << endl; break;
    case Thu: cout << "Thu" << endl; break;
    case Fri: cout << "Fri" << endl; break;
    case Sat: cout << "Sat" << endl; break;
    default: cout << "Incorrect day" << endl;
    }
}
```

```
// Overload prefix ++ operator to add one to Days object: ++days.
Days operator++() {
    Days days(day); // Save the original value
    switch (this->day) {
    case Sun: this->day = Mon; break;
    case Mon: this->day = Tue; break;
    case Tue: this->day = Wed; break;
    case Wed: this->day = Thu; break;
    case Thu: this->day = Fri; break;
    case Fri: this->day = Sat; break;
    case Sat: this->day = Sun; break;
    default: cout << "Incorrect day" << endl;
    }
    days.day = this->day; // What happens if remove this line of code?
    cout << "For debugging: the value that prefix ++ returns is: "
    << days.day << endl;
    return days; // return the value that has been increased
}
```

```
// Overload postfix ++ operator to add one to Days object: days++.
// Days operator++(int) //This parameter indicates ++ follows a parameter
Days days(day); // Save the original value
switch (this->day) {
case Sun: this->day = Mon; break;
case Mon: this->day = Tue; break;
case Tue: this->day = Wed; break;
case Wed: this->day = Thu; break;
```