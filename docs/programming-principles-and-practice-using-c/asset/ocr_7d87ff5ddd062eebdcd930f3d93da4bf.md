```
if (cin >> n) return n;
cout << "Sorry, that was not a number; please try again\n";
skip_to_int();
}
}
```

Basically, get_int() stubbornly keeps reading until it finds some digits that it can interpret as an integer. If we want to get out of get_int(), we must supply an integer or end of file (and end of file will cause get_int() to throw an exception).

Using that general get_int(), we can write the range-checking get_int():

```
int get_int(int low, int high)
{
    cout << "Please enter an integer in the range "
    << low << " to " << high << " (inclusive):\n";

    while (true) {
        int n = get_int();
        if (low<= n && n<=high) return n;
        cout << "Sorry "
        << n << " is not in the [" << low << ":" << high
        << "] range; please try again\n";
    }
}
```

This get_int() is as stubborn as the other. It keeps getting ints from the non-range get_int() until the int it gets is in the expected range.

We can now reliably read integers like this:

```
int n = get_int(1,10);
cout << "n: " << n << endl;

int m = get_int(2,300);
cout << "m: " << m << endl;
```

Don't forget to catch exceptions somewhere, though, if you want decent error messages for the (probably rare) case when get_int() really couldn't read a number for us.

# 10.7.2 Separating dialog from function

The get_int() functions still mix up reading with writing messages to the user. That's probably good enough for a simple program, but in a large program we might want to vary the messages written to the user. We might want to call get_int() like this: