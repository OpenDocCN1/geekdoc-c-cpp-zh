```
{
    throw new ArgumentException("Argument must be 1 or 0");
}
}
```

+   6. In the set accessor, if value is 1, add code to set the bit specified by the index object in the registerData field to 1; otherwise, set this bit to 0.

> Hint: Use the compound assignment operators |= and &= to set a specified bit in an integer value to 1 or 0. Use the expression (1 << index) to determine which bit in the integer value to set.

Your code should resemble the following code example.

```
public int this[int index]
{
    get
    {
        bool isSet = (registerData & (1 << index)) != 0;
        return isSet ? 1 : 0;
    }
    set
    {
        if (value != 0 && value != 1)
        {
            throw new ArgumentException("Argument must be 1 or 0");
        }

        if (value == 1)
            registerData |= (1 << index);
        else
            registerData &= ~(1 << index);
    }
}
```

+   7. Build the solution and correct any errors:

+   • On the Build menu, click Build Solution. Correct any errors.