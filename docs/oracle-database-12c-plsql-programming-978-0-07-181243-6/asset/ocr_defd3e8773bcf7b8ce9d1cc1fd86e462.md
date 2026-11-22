The index value is initialized one below the start of the range on line 3. The counter logic occurs once at the top of the loop, on line 8. The CONTINUE WHEN statement manages skipping iterations through the loop, and line 14 can only be reached when the index value is an odd number. The good, the bad, and the ugly versions of the WHILE loop sample program all print only odd numbers in the following range:

![](bbox=[0.06, 0.2, 0.25, 0.25])

Although the logic to use a CONTINUE statement in a WHILE loop works, there's another approach with the GOTO statement and a label. Together, they also let us avoid implementing and maintaining the index counter logic in two places. However, the GOTO statement requires us to put the counter at the bottom of the loop to work.

The next program demonstrates the GOTO and label construct by using a decrementing version of the earlier program:

```
SQL> DECLARE
  2    lv_counter NUMBER := 6;
  3
  4  BEGIN
  5    WHILE (lv_counter > 0) LOOP
  6      /* True for all even numbers. */
  7      IF MOD(lv_counter,2) = 0 THEN
  8        /* Must branch to the index counter logic to avoid
  9        an infinite loop. */
 10      GOTO decrement_index;
 11      ELSE /* Collects all repeatable statements. */
 12        dbms_output.put_line('Index ['||lv_counter||'].' );
 13      END IF;
 14
 15     << decrement_index >>
 16     /* Decrement here for all iterations. */
 17     lv_counter := lv_counter - 1;
 18    END LOOP;
 19  END;
 20 /
```

Line 6 still checks for even numbers, but when the IF statement is true, it redirects processing to the decrement_index label. The decrement_index label on line 14 is where you find the decrementing logic.

As you've seen, the WHILE loop is useful when you want to guard entry to a loop. On the downside, the WHILE loop can limit how you skip logic with a CONTINUE or CONTINUE WHEN statement if you don't understand the logic or approach.

The CONTINUE and CONTINUE WHEN statements should eliminate any need to ever use a GOTO statement. The GOTO statement and label should be avoided.