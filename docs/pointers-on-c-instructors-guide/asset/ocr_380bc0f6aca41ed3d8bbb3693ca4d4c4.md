```
if ( digit != '0' || pat_char == SIGNIFICANCE_START ) {
    if ( !significance ) {
        first_digit = pattern;
        significance = TRUE;
    }
    break;
default:
    digit = pat_char;
    break;
}
/**
 * Store the proper character in the result.
 */
*pattern = significance ? digit : fill;
}
return first_digit;
}
```

# Solution 9.17