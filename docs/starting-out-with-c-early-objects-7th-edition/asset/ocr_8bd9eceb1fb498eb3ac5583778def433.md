because ostream parameters should never be passed by value.

In addition, the stream insertion operator should return its stream parameter so that several output expressions can be chained together, as in

```
cout << b[ 0 ] << ' ' << b[ 1 ] << endl;
cout << *c << ' ' << *c << ' ' << c;
```

Putting all of this together, we see that the stream insertion operator should be written as

```
ostream operator<<( ostream output, Length &l) {
 output << l.getFeet() << " ft. " << l.getInches() << " inches";
 return output;
}
```

Overloading the stream output operator is useful because it allows for the various fields of a complex class to be labeled during output.

Overloading the stream input operator is similar, except that the class parameter signifying the object to be read into must be passed by reference. Thus the header for the stream input operator looks like this:

```
istream operator>>( istream cin, Length &l);
```

The full implementation of this function can be found in lines 3-18 of the following listing of Length.cpp. At first glance, the function appears to be useful in that it relieves the programmer of the necessity of issuing prompts for the different parts of the object when the user is entering data at the screen and keyboard. Notice, however, that this operator can be used to read Length objects from a non-keyboard source such as a file or network connection.