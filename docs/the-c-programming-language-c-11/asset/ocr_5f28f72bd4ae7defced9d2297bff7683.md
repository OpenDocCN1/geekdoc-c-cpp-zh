```
int main()
{
    Money m;
    while (cin>>m)
        cout << m << "\n";
}
```

The output of this simple program should be acceptable as its input. Furthermore, the output produced by a second run given the output from a first run should be identical to its input.

A plausible input operator for Money would be:

```
istream& operator>>(istream& s, Money& m)
{
    istream::sentry guard(s); // see io_esentry_
    if (guard) {
        ios_base::iostate state = 0; // good
        istrambuf_iterator<char> eos;
        string str;
        use_facet<money_get<char>::get(s,eos,true,state,str);
        if (state==0 || state==ios_base::eofbit) { // set value only if get() succeeded
            long long i = stoll(str); // $36.3.5
            if (errno==ERANGE) {
                state = ios_base::failbit;
            } else {
                m = i; // set value only if conversion to long long succeeded
                s.setstate(state);
            }
        }
    }
    catch (...) {
        handle_ios_exception(s); // see $39.4.2.2
    }
    return s;
}
```

I use the get() that reads into a string because reading into a double and then converting to a long long could lead to loss of precision.

The largest value that can be exactly represented by a long double may be smaller than the largest value that can be represented by a long long.

# 39.4.4 Date and Time Formatting

Date and time formats are controlled by time_get<C,In> and time_put<C,Out>. The representation of dates and times used is tm (§43.6).