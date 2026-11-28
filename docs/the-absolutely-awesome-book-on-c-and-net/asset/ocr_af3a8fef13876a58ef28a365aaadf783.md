recover from expected exceptions in a very specific way, for example:

+   - If a user selected a non-existing or invalid file, we can allow her/him to select a different file or cancel the action.

+   - If a network operation timed out, we can retry it or invite the user to check her/his network connectivity.

For remaining unexpected exceptions, e.g. a NullReferenceExceptions caused by a bug in code, we can show the user a generic error message, giving him an option to report the error, or log the error automatically without user intervention.

It is also very important to avoid swallowing exceptions:

```
catch (Exception ex)
{
}
```

Doing this is bad for both the user and the developer. The user might incorrectly assume that an action succeeded, whereas it failed silently or did not complete. The developer will not get any information about the exception, not being aware that she/he might need to fix something in the application.

Silently hiding errors is only appropriate in very specific scenarios, for example to catch exceptions thrown when attempting to log an error in the handler for unexpected exceptions. Even if we attempted to log this new error or retried logging the original error, there is a high probability that it would still fail. Silently aborting is probably the lesser evil in this case.

When writing exception-handling code, it is important to do it in the right place. You might be tempted to do it as close to the origin of the exception as possible, e.g. at the level of each individual method:

```
void MyMethod() {
    try {
        // actual method body
    }
    catch (Exception ex) {
        // exception handling code
    }
}
```