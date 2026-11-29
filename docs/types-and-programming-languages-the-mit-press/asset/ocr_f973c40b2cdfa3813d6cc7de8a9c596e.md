```
csucc = \n:CNat. \nX. \nS:X->X. \nZ:X. s (n [X] s z);
```

+   > csucc : CNat -> CNat

That is, csucc n returns an element of CNat that, given s and z, applies s to z, n times (by applying n to s and z), and then once more. Other arithmetic operations can be defined similarly. For example, addition can be defined either in terms of successor,

```
cplus = \m:CNat. \n:CNat. m [CNat] csucc n;
```

+   > cplus : CNat -> CNat -> CNat

or more directly:

```
cplus = \m:CNat. \n:CNat. \nX. \nS:X->X. \nZ:X. m [X] s (n [X] s z);
```

+   > cplus : CNat -> CNat -> CNat

If our language also includes primitive numbers (figure 8-2), then we can convert from Church numerals to ordinary ones using the following function:

```
cnat2nat = \m:CNat. m [Nat] (\n:Nat. succ(n)) 0;
```

+   > cnat2nat : CNat -> Nat

This allows us to verify that our operations on Church numerals actually compute the desired arithmetic functions:

```
cnat2nat (cplus (csucc c0) (csucc (csucc c0)));
```

+   > 3 : Nat

# 23.4.6 EXERCISE [RECOMMENDED, **]: Write a function iszero that will return tru when applied to the Church numeral c0 and fls otherwise.

# 23.4.7 EXERCISE [**--]: Verify that the terms

```
ctimes = \m:CNat. \n:CNat. \nX. \nS:X->X. n [X] (m [X] s);
```

+   > ctimes : CNat -> CNat -> CNat

```
cexp = \m:CNat. \n:CNat. \nX. n [X->X] (m [X]);
```

+   > cexp : CNat -> CNat -> CNat

have the indicated types. Give an informal argument that they implement the arithmetic multiplication and exponentiation operators.

# 23.4.8 EXERCISE [RECOMMENDED, **]: Show that the type