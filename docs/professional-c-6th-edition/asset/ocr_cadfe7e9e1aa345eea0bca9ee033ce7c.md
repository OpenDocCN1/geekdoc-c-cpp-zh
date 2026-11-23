```
// Simulate printfn-style "%(0:6)" with streams
printfn("This should be '000123': {0:6}", i);
cout << "This should be '000123': " << setfill('0') << setw(6) << i << endl;
// Fill with *
cout << "This should be '**123': " << setfill('*') << setw(6) << i << endl;
// Reset fill character
cout << setfill( ' ');
```

```
// Floating-point values
double dbl { 1.452 };
double dbl2 { 5 };
cout << "This should be ' 5': " << setw(2) << noshowpoint << dbl2 << endl;
cout << "This should be '5': " << setw(7) << dbl2 << endl;
cout << "Reset fill character of 1.452: " << setw(7) << setfill('0') << dbl << endl;
// Reset fill character
cout << setfill( ' ');
```

```
// Instructs cout to start formatting numbers according to your location.
// Chapter 21 explains the details of the imbue() call and the locale object.
cout << imbue( locale{ "" } );
```

```
// Format numbers according to your location
cout << "This is 1234567 formatted according to your location: " << 1234567
<< endl;
```

```
// Monetary value. What exactly a monetary value means depends on your
// location. For example, in the USA, a monetary value of 120000 means 120000
// dollar cents, which is 1200.00 dollars.
cout << "This should be a monetary value of 120000, "
<< " formatted according to your location: "
<< put_money(12000000) << endl;
```

```
// Date and time
time_t t_t { time(nullptr) }; // Get current system time.
tm t { *localtime(&t_t) }; // Convert to local time.
cout << "This should be the current date and time"
<< " formatted according to your location: "
<< put_time(&t, "%c") << endl;
```

```
// Quoted string
cout << "This should be: \"Quoted string with \\\"embedded quotes\\\".\" : "
<< quoted("Quoted string with \"embedded quotes\".") << endl;
```

> NOTE With Microsoft Visual C++, this example might give you a security-related error or warning on the call to localtime( ). You can either switch to using localtime_s( ) or temporarily disable this warning using a #pragma. See the downloadable source code archive.

If you don't care for the concept of manipulators, you can usually get by without them. Streams provide much of the same functionality through equivalent member functions like precision( ). For example, take the following line:

```
cout << "This should be '1.2346': " << setprecision(5) << 1.23456789 << endl;
```