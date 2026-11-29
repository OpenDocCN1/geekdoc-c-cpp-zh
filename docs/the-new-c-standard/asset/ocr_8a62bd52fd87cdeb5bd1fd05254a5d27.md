```
}
else
    arr[loop] = glob;
if (loop != NUM_ELEMS)
/* ... */
}
}
void f_3(void)
{
    _Bool terminate_early = 0;

    for (int loop = 0; (loop < NUM_ELEMS) && !terminate_early; loop++)
    {
        ...
        if (glob < NUM_ELEMS/2)
        {
            glob++;
            if (arr[loop] == SPECIAL_VAL)
                terminate_early = 1;
        }
    }
    else
        arr[loop] = glob;
    if (terminate_early)
    /* ... */
}
```

Looking at the controlling expression in f_1 and f_2 it appears to be easy to deduce the condition under which the loop will terminate. However, in both cases the body of the loop contains a test that also effectively terminates the loop (in the case of f_2 the body of the loop has increased in complexity by the introduction of an if statement). The function f_3 handles the case where guidelines recommend against modifying the loop control variable in the loop body.

Any guideline recommendation needs to be based on a comparison of the costs and benefits of the loop constructs in these cases (and other cases). Your author knows of no studies that provide the information needed to make such a comparison. For this reason this coding guideline subsection is silent on the issue of how loops might terminate. A loop where it is known, at translation time, that the number of iterations is zero, is a loop containing redundant code. The issue of redundant code is discussed elsewhere.

# 1767 The repetition occurs regardless of whether the loop body is entered from the iteration statement or by a jump. DR288

# Commentary

This is a requirement on the implementation.
This sentence was added by the response to DR #268.

# Other Languages

Many languages (e.g., Pascal, Ada) treat loop bodies as indivisible entities and do not permit a jump into them (although it is usually possible to jump out of them).

# Coding Guidelines

Some coding guideline documents recommend against jumping into the body of a loop. One argument is that a reader of the source may not notice that a loop could be entered in this way and makes a modification that fails to take this case into account (i.e., introduces a fault).

There are a variety of situations where jumping into the body of a loop may result in code that is less likely to contain faults and be less costly to maintain (see the example given for the goto statement).