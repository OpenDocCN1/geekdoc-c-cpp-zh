switch statement, although fallthrough can result in very succinct code in some circumstances, thus it is employed.

# Example:

```
void process_alert(Alert alert)
{
    switch (alert) {
    case Alert::Yellow:
        evacuate();
    // Compiler emits a warning here

    case Alert::Red:
        trigger_alarm();

    // this needs semicolon
    // [[fallthrough]];
    // Warning suppressed by
    // [[fallthrough]]

    case Alert::Blue:
        record_alert();
        return;

    case Alert::Orange:
        return;
    }
}
```

+   6. likely: For optimization of assertions that have a higher chance of being executed than others. For testing reasons, Likely is now included in the current version of the GCC compiler.