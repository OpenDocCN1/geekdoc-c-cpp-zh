```
cout << "Line 19: Additional suitcase charges: $"       //Line 19
     << additionalCharges << endl;                //Line 20
return 0;                                        //Line 21
}                                                //Line 22
```

# Sample Run:

Line 10: Enter suitcase dimensions (length + width + depth) in inches: 110
Line 14: Enter suitcase weight: 49
Line 19: Additional suitcase charges: $50.00

# Relational Operators and the string Type

The relational operators can be applied to variables of type string. Variables of type string are compared character by character, starting with the first character and using the ASCII collating sequence. The character-by-character comparison continues until either a mismatch is found or the last characters have been compared and are equal. The following example shows how variables of type string are compared.

# EXAMPLE 4-15

Suppose that you have the following statements:

```
string str1 = "Hello";
string str2 = "Hi";
string str3 = "Aie";
string str4 = "Bill";
string str5 = "Big";
```

The following expressions show how string relational expressions evaluate.

| Expression | Value / Explanation |
| :--- | :--- |
| str1 < str2 | true<br>str1 = "Hello" and str2 = "Hi". The first characters of str1 and str2 are the same, but the second character 'e' of str1 is less than the second character 'i' of str2. Therefore, str1 < str2 is true. |
| str1 > "Hen" | false<br>str1 = "Hello". The first two characters of str1 and "Hen" are the same, but the third character 'l' of str1 is less than the third character 'n' of "Hen". Therefore, str1 > "Hen" is false. |