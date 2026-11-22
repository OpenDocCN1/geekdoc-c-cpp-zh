c. If x is 0, add 1 to zero_count. If x is negative, add x to minus_sum. If x is greater than 0, add x to plus_sum.

# 4.4 if Statements with Compound Statements

This section describes if statements having compound statements after the condition or the keyword else. When the symbol { follows the condition or else, the C compiler either executes or skips all statements through the matching }.

Suppose you are a biologist studying the growth rate of fruit flies. The if statement

```
if (pop_today > pop_yesterday) {
    growth = pop_today - pop_yesterday;
    growth_pct = 100.0 * growth / pop_yesterday;
    printf("The growth percentage is %.2f\n", growth_pct);
}
```

computes the population growth from yesterday to today as a percentage of yesterday's population. The compound statement after the condition executes only when today's population is larger than yesterday's. The first assignment computes the increase in the fruit fly population, and the second assignment converts it to a percentage of the original population, which is displayed.

As manager of a company's automobile fleet, you keep records of the safety ratings of the fleet cars. In the if statement that follows, the true task makes a record of an automobile (auto_id) whose crash test rating index (ctri) is at least as low (good) as the cutoff you have established for acceptable safe cars (MAX_SAFE_CTRI). The false task records an auto whose ctri does not meet your standard. In either case, an appropriate message is displayed, and one is added to the count of safe or unsafe cars. Both the true and false tasks are compound statements.

```
if (ctri <= MAX_SAFE_CTRI) {
    printf("Car #%d: safe\n", auto_id);
    safe = safe + 1;
} else {
    printf("Car #%d: unsafe\n", auto_id);
    unsafe = unsafe + 1;
}
```