# Using OutputFieldRangedMapped

The **OutputFieldRangedMapped** field object allows an input field to be mapped into a specific range. The range that is usually chosen is a range that is either close to -1 to +1 or 0 to +1. The following line of code shows how to use **OutputFieldRangedMapped**.

```
norm.AddOutputField(
    new OutputFieldRangeMapped(inputField,0.0,1.0));
```

In the above code, the field **InputField** is mapped to a range between 0.0 and 1.0. This is one of the most commonly used neural network normalization techniques.

# Using OutputFieldEncode

The **OutputFieldEncode** field object allows different ranges of an input field to be mapped to output field values. The following code shows a typical set up for this field type.

```
OutputFieldEncode encode = new OutputFieldEncode(inputField);
encode.AddRange(0, 999, 0.1);
encode.AddRange(1000, 1999, 0.2);
encode.AddRange(2000, 2999, 0.3);
encode.CatchAll = 0.5;
```

Here you see an encode field that will encode three different ranges. This code also includes a 'catch all'. If the input field is between 0 and 999 the output value will be 0.1. Likewise if the input field is between the other two ranges the output will be either 0.2 or 0.3. If the input field does not match any of the ranges provided, the output will be the 'catch all' value of 0.5. If a 'catch all' value was not provided, the 'catch all' defaults to zero. The **OutputFieldEncode** field can provide more precise control than **OutputFieldRangeMapped** field; however, the ranges need to be defined manually.