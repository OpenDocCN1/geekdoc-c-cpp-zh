| exception | An exception occurred during the execution of an action. |
| expired-token | An authentication token expired. |
| io | An input/output error occurred. |
| memory | Out of memory. |
| network | Networking failure. |
| session-retry | An action restarted and results already returned should be ignored. |
| unknown | The reason is unknown. |

The last two attributes to note are status and status_code. The status attribute of CASResults contains a human-readable formatted message that describes the action result. The status_code is a numeric code that can be supplied to Technical Support if further assistance is required. The code contains information that might be useful to Technical Support for determining the source of the problem.

# Using CAS Action Exceptions

As mentioned previously, it is possible for SWAT to raise an exception when an error or warning occurs in a CAS action. This is enabled by setting an option in the SWAT package. We haven't covered SWAT options yet. It is covered in the next section in this chapter. However, the simplest way to enable exceptions is to submit the following code:

```
In [ 62]: swat.options.cas.exception_on_severity = 2
```

This causes SWAT to throw a swat.SWATCASActionError exception when the severity of the response is 2. For exceptions to be raised on warnings and errors, you set the value of the option to 1. Setting it to None disables this feature.

The swat.SWATCASActionError exception contains several attributes that contain information about the context of the exception when it was raised. The attributes are described in the following table:

| Attribute | Description |
| --- | --- |