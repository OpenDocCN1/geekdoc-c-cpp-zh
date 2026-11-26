# Program 1.56: Determining if there are any missing values for all variables in a data set

```
**Primary function: MISSING
**Other function: DIM;
**First, create a data set for testing;
data test_miss;
    input @1 (X Y Z) (1.)
          @4 (A B C D) ($1.);
datalines;
123ABCD
.7  FF
987RONC
;
title "Count of Missing Values";
data find_miss;
    set test_miss end=Last;
    array set_miss _numeric_;
    array chars[*] _character_;
    do i = 1 to dim(nums);
        if missing(nums[i]) then NN + 1;
    end;
    do i = 1 to dim(chars);
        if missing(chars[i]) then NC + 1;
    end;
    file print;
    if Last then put NN "numeric and " NC "character values missing";
run;
```

# Explanation

Notice that the MISSING function can take either a numeric or a character argument. In this program, since you need to have separate arrays for the character and numeric variables, you could have just as easily used the standard period and blank to represent missing values. Because of the END= option in the SET statement, the program outputs the counts when the last observation is processed from the data set TEST_MISS. Here is the output from this program:

| Count of Missing Values |
|---|
| 2 Numeric and 1 Character values missing |