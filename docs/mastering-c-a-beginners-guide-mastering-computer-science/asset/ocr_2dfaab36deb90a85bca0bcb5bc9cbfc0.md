```
(int)month.may );
"enum is " +
} )
}
}
```

+   * Output:
+       The value of jan in month enum is 0.
+       The value of feb in month enum is 1.
+       The value of mar in month enum is 2.
+       The value of apr in month enum is 3.
+       The value of may in month enum is 4.

As discussed above, that the default value of the first enum member is set to 0, and it increases by 1 for the further data members of enum. However, the user can also change these default value:

```
enum days {
    day1 = 1,
    day2 = day1 + 1,
    day3 = day1 + 2
    .
    .
    .
}
```

In the above example, day1 is assigned value '1' by the user, day2 will be assigned value '2' and similar is the case with day3 member. So you have to just change the value of the first data member of enum, further data members of enums will increase by 1 than the previous one automatically.