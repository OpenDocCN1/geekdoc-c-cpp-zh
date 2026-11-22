One of the neat features of PL/SQL is the conditional EXIT statement. A conditional EXIT statement collapses the IF block into a single line of code. The following examples show techniques for guard-on-entry and guard-on-exit loops with conditional EXIT statements:

# Guard-on-Entry Loop

```
LOOP
[counter_management_statements;]
EXIT WHEN NOT entry_condition;
repeating_statements;
END LOOP;
```

# Guard-on-Exit Loop

```
LOOP
repeating_statements;
[counter_management_
statements;]
EXIT WHEN exit_condition;
END LOOP;
```

You should take careful note that the counter management logic for guard-on-entry loops must precede the exit management logic. Some developers mistakenly think it belongs below the repeating logic because that's where it goes in a guard-on-exit loop. Any language, like PL/SQL, that supports a GOTO or CONTINUE statement requires that the counter logic precede the exit management logic in a loop. That's because a CONTINUE statement stops an iteration through the loop and restarts at top of the loop. A badly crafted GOTO and label combination also could do the same thing. If the counter logic follows the repeating statements, it would be skipped anytime the CONTINUE statement runs. Skipping the counter management logic can create an undesired infinite loop.

While the preceding logic seems simple and direct, it often appears to get lost in the process of writing code. That's because databases aren't two-valued logic models. They are three-valued logic models, and that means you must manage the possibility of null values. Null values typically occur when you're writing dynamic loops rather than static ones. Dynamic loops require safeguarding logic prior to loop entry, regardless of whether it's a guard-on-entry loop or a guard-on-exit loop.

# Static Simple Loops

Let's examine anonymous block programs to demonstrate a guard-on-entry loop and a guard-on-exit loop. Although, you should note that anonymous and named block programs use PL/SQL simple loops. We can identify simple loops based on the starting and ending reserved words— LOOP and END LOOP.

# Guard-on-Entry Loops

Guard-on-Entry Loops The loop's entry guard compares the value of the lv_counter variable and a numeric constant to see if one is greater than the other. While that condition is true, the program continues to run the statements inside the loop.

The following program is the simplest approach to a guard-on-entry loop because it guarantees both of the operands aren't null values:

```
SQL> DECLARE
2  lv_counter NUMBER := 1;
3  BEGIN
4  LOOP
5  -- Increment-by-one logic.
6  lv_counter := lv_counter + 1;
7  -- Entry guard, with a sentinel value of 3.
8  IF NOT lv_counter < 3 THEN
9  EXIT;
10 END IF;
```