Note that if processMe were declared final, a compiler error would result at the attempted assignment.

# Compliant Solution

This compliant solution correctly processes each object in the collection no more than once.

```
Collection<ProcessObj> processThese = // ...
for (final ProcessObj processMe: processThese) {
    if (someCondition) { // found the item to skip
        someCondition = false;
        continue; // skip by continuing to next iteration
    }
    processMe.doTheProcessing(); // process the object
}
```

# Risk Assessment

Assignments to the loop variable of an enhanced for loop (for-each idiom) fail to affect the overall iteration order, lead to programmer confusion, and can leave data in a fragile or inconsistent state.

| Rule | Severity | Likelihood | Remediation Cost | Priority | Level |
|---|---|---|---|---|---|
| DCL02-J | low | unlikely | low | P3 | L3 |

Automated Detection This rule is easily enforced with static analysis.

# Bibliography

[JLS 2005] §14.14.2, The Enhanced for Statement