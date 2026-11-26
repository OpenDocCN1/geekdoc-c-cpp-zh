# Programming Techniques

# Multiple DATA Steps

This program includes multiple DATA steps and subsequently reads data five times from the same Retail.Customer data set. Individual subsetting IF statements appear in five separate DATA steps.

```
data retail.UnitedStates;
  set retail.customer;
  if country='US';
run;
```

```
data retail.France;
  set retail.customer;
  if country='FR';
run;
```

```
data retail.Italy;
  set retail.customer;
  if country='IT';
run;
```

```
data retail.Germany;
  set retail.customer;
  if country='DE';
run;
```

```
data retail.Spain;
  set retail.customer;
  if country='ES';
run;
```

# A Single DATA Step

This program uses only one DATA step to create five output data sets. The data set Retail.Customer is read only once. Also, IF-THEN/ELSE statements are used to conditionally output data to specific data sets.

```
data retail.UnitedStates
  retail.France
  retail.Italy
  retail.Germany
  retail.Spain;
set retail.customer;
if country='US' then output retail.UnitedStates;
else if country='FR' then output retail.France;
else if country='IT' then output retail.Italy;
else if country='DE' then output retail.Germany;
else if country='ES' then output retail.Spain;
run;
```

# General Recommendations

+   When creating multiple subsets from a SAS data set, use a single DATA step with IF-THEN/ELSE IF logic to output to appropriate data sets.

+   Because data can be cached in Windows and UNIX, there might not be dramatic I/O differences between the two programs.