# Program 21 (continued)

```
20      << "wish to purchase: ";
21      cin >> partNum;
22
23      // Set the numeric output formatting
24      cout << fixed << showpoint << setprecision(2);
25
26      // Determine and display the correct price
27      if (partNum == "S-29A")
28          cout << "The price is $ << PRICE_A << endl;
29      else if (partNum == "S-29B")
30          cout << "The price is $ << PRICE_B << endl;
31      else
32          cout << partNum << " is not a valid part number.\n";
33      return 0;
34  }
```

# Program Output with Example Input Shown in Bold

The stereo part numbers are:
Boom Box: part number S-29A
Shelf Model: part number S-29B
Enter the part number of the stereo you
wish to purchase: S-29A [Enter]
The price is $249.00

# Checkpoint

+   22 Indicate whether each of the following relational expressions is true or false.
+   Refer to the ASCII table in the appendix "The ASCII Character Set" if necessary.
+   A) 'a' < 'z'
+   B) 'a' == 'A'
+   C) '5' < '7'
+   D) 'a' < 'A'
+   E) '1' == 1
+   F) '1' == 49

+   23 Indicate whether each of the following relational expressions is true or false.
+   Refer to the ASCII table in the appendix "The ASCII Character Set" if necessary.
+   A) "BILL" == "BILL"
+   B) "Bill" < "Bill"
+   C) "Bill" < "Bob"
+   D) "189" > "23"
+   E) "189" > "Bill"
+   F) "Mary" < "MaryEllen"
+   G) "MaryEllen" < "Mary Ellen"