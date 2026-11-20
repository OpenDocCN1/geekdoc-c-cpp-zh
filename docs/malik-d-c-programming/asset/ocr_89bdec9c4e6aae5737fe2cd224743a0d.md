```
string str1 = " very ";
string str2 = "Lisa";
cout << "Line 6: firstString = " << firstString
<< endl;
firstString.insert(10, str1);
cout << "Line 8: After insert; firstString = "
<< firstString << endl;
cout << "Line 9: secondString = " << secondString
<< endl;
secondString.insert(11, 5, '!');
cout << "Line 11: After insert; secondString = "
<< secondString << endl;
cout << "Line 12: thirdString = " << thirdString
<< endl;
thirdString.replace(0, 5, str2);
cout << "Line 14: After replace, thirdString = "
<< thirdString << endl;
return 0;
}
```

# Sample Run:

+   - Line 6: firstString = Cloudy and warm.
+   - Line 8: After insert; firstString = Cloudy and very warm.
+   - Line 9: secondString = Hello there
+   - Line 11: After insert; secondString = Hello there!!!!!
+   - Line 12: thirdString = Henry is taking programming I.
+   - Line 14: After replace, thirdString = lisa is taking programming I.

The output of this program is self-explanatory. The details are left as an exercise for you.

# EXAMPLE 7-17 (substr FUNCTION)

Consider the following statements:

```
string sentence;
string str;
sentence = "It is cloudy and warm.";
```