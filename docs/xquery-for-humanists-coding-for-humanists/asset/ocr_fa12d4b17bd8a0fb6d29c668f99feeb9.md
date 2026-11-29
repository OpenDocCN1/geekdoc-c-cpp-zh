longer; it just stops with a friendly message. On the other hand, it's not apparent from this message just what went wrong. Did the web service respond with garbled data? Did we supply a malformed URL? Or did something else happen?

You can determine much of this information when using try/catch expressions. Whenever an error occurs and a catch clause is invoked, the processor will capture information about that error and provide it to you through several pre-defined variables. You can review the full list of the error variables in the XQuery Recommendation.10 Here, we'll focus on just two of the seven variables: $err:code and $err:description. By using these variables in your catch clauses, you can provide richer information about what tripped things up in the first place. Consider the following version of our try/catch expression:

```
try
{
    local:fetch-data (
        "https://archive.org/metadata/
        heirofredlyffe00yong"
    )
}
catch *
{
    "I caught this error: " || $err:code ||
    " with this description: " || $err:description
}
```

This expression will output the following message: I caught this error: err:FOER0000 with this description: Halted on error (). Now we have at least some insight into what happened.

Of course, we're not simulating the real error that would occur if a web service failed to respond to our request. We can fix that by adding information to the fn:error() function. The fn:error() function comes in a variant that takes two additional arguments: an error code and an error description. Here we've written a version of the function that