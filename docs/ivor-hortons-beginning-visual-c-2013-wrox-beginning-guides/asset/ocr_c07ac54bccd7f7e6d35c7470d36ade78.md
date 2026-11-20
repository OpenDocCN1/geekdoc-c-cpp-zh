```
int main()
{
    CMessage motto1 { "The devil takes care of his own. " };
    CMessage motto2 { "If you sup with the devil use a long spoon.\n" };
    CMessage motto3;
    cout << " Executing: motto3 = motto1 + motto2 " << endl;
    cout << " Done! " << endl << endl;

    cout << " Executing: motto3 = motto3 + motto1 + motto2 " << endl;
    motto3 = motto1 + motto2 + motto3;
    cout << " Done! " << endl << endl;

    cout << " motto3 contains." << endl;
    motto3.showIt();

    return 0;
}
```

This example produces the following output:

```
Constructor called.
Constructor called.
Constructor called.
Executing: motto3 = motto1 + motto2
Add operator function called.
Constructor called.
Copy constructor called.
Destructor called.
Assignment operator function called.
Destructor called.
Done!!

Executing: motto3 = motto3 + motto1 + motto2
Add operator function called.
Constructor called.
Copy constructor called.
Destructor called.
Add operator function called.
Copy constructor called.
Copy constructor called.
Destructor called.
Copy constructor called.
Assignment operator function called.
Destructor called.
Destructor called.
Done!!

motto3 contains:
The devil takes care of his own. If you sup with the devil use a long spoon.
The devil takes care of his own. If you sup with the devil use a long spoon.

Destructor called.
Destructor called.
Destructor called.
```