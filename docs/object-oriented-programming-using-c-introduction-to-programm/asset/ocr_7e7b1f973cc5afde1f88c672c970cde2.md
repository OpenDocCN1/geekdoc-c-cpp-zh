```
istream& operator>>(istream& in, KennelReservation& res)
{
    throw (RangeException())

    cout << "Enter kennel # ";
    in >> res.kennelNumber;
    cout << "Enter month ";
    in >> res.month;
    cout << "Enter day ";
    in >> res.day;

    try
    {
        in >> res.dog; // call to Dog operator>>( )
    }
    catch (RangeException re)
    {
        cout << endl << "Note - as of January first" << endl <<
            "owners of dogs that are " << re.getUser( ) <<
            " years old " << endl <<
            "are required to purchase " <<
            "a $20 insurance policy" << endl << endl;
        throw;
    }
    return in;
}
```

Figure 12-34 A function that handles, then rethrows, an exception

Figure 12-35 shows an execution of the program in Figure 12-31 into which the revised KennelReservation class operator>>() function has been inserted. You can see from the output that when an exception is thrown from the Dog class, the KennelReservation class handles it by displaying the insurance message, and then main() handles it further by displaying the reminder to check with the owner about the accuracy of the age.

![](bbox=[0.203, 0.703, 0.83, 0.903])

Figure 12-35 Typical execution of the program in Figure 12-34