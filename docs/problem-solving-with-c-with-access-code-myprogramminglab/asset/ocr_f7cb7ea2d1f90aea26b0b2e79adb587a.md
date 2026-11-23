```
//Precondition: 0 <= position < get_size().
//Returns the temperature that was added in position
//specified. The first temperature that was added is
//in position 0.
bool full() const;
friend ostream& operator <<(ostream& outs,
        const TemperatureList& theObject);
private:
    double list[MAX_LIST_SIZE];//of temperatures in
    //Fahrenheit
    int size; //number of array positions filled
};
```

You also need to add the following member function definitions:

```
int TemperatureList::get_size() const
{
    return size;
}
```

```
//Uses iostream and cstdlib:
```

```
double TemperatureList::get_temperature (int position) const
{
    if ((position >= size) || (position < 0))
    {
        cout << "Error: "
             << " reading an empty list position.\n";
        exit(1);
    }
    else
        return (list[position]);
}
```

23. The constructor is named MyClass, the same name as the name of the class. The destructor is named ~MyClass.

24. The dialogue would change to the following:

```
What is your name?
Kathryn Janeway
We are Borg
We will meet again Kathryn Janeway
Good-bye cruel world! The short life of
this dynamic array is about to end.
Good-bye cruel world! The short life of
this dynamic array is about to end.
End of demonstration
```