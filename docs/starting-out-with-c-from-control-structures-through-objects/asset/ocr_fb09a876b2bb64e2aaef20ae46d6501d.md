# Program 4-21 (continued)

```
// Set the numeric output formatting
cout << fixed << showpoint << setprecision(2);

// Determine and display the correct price
if (partNum == "S-29A")
    cout << "The price is $" << PRICE_A << endl;
else if (partNum == "S-29B")
    cout << "The price is $" << PRICE_B << endl;
else
    cout << partNum << " is not a valid part number.\n";
return 0;
}
```

# Program Output with Example Input Shown in Bold

The stereo part numbers are:
Boom Box: part number S-29A
Shelf Model: part number S-29B
Enter the part number of the stereo you
wish to purchases. S-29A [Enter]
The price is $249.00

# Checkpoint

+   4.22 Indicate whether each of the following relational expressions is true or false. Refer to the ASCII table in Appendix B if necessary.
+   A) 'a' == 'z'
+   B) 'a' <= 'z'
+   C) '5' < '7'
+   D) 'a' < 'A'
+   E) '1' == 1
+   F) '1' == 49

+   4.23 Indicate whether each of the following relational expressions is true or false. Refer to the ASCII table in Appendix B if necessary.
+   A) "BILL" == "BILL"
+   B) "Bill" < "BILL"
+   C) "Bill" < "Bob"
+   D) "189" > "23"
+   E) "189" > "Bill"
+   F) "Mary" < "MaryEllen"
+   G) "MaryEllen" < "Mary Ellen"