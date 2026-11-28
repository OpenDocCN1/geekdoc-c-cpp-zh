Programs typically support varying levels of protection. Some information, such as access times, can be safely logged. Some information can be logged, but the log file must be restricted from everyone but particular administrators. Other information, such as credit card numbers, can be included in logs only in encrypted form. Information, such as passwords, should not be logged at all.

For the following code examples, the log lies outside the trust boundary of the information being recorded. Also, normal log messages should include additional parameters such as date, time, source event, and so forth. This information has been omitted from the following code examples for brevity.

# Noncompliant Code Example

In this noncompliant code example, a server logs the IP address of the remote client in the event of a security exception. This data can be misused, for example, to build a profile of a user's browsing habits. Such logging may violate legal restrictions in many countries.

When the log cannot contain IP addresses, it should not contain any information about a SecurityException, because it might leak an IP address. When an exception contains sensitive information, the custom MyExceptionReporter class should extract or cleanse it before returning control to the next statement in the catch block (see rule ERR00-J).

```
public void logRemoteIPAddress(String name) {
    Logger logger = Logger.getLogger("com.organization.Log");
    InetAddress machine = null;
    try {
        machine = InetAddress.getByName(name);
    } catch (UnknownHostException e) {
        Exception e = MyExceptionReporter.handle(e);
    } catch (SecurityException e) {
        Exception e = MyExceptionReporter.handle(e);
        logger.severe(name + " : " + machine.getHostAddress() + " : " +
                e.toString());
    }
}
```

# Compliant Solution

This compliant solution does not log security exceptions except for the logging implicitly performed by MyExceptionReporter.

```
// ...
catch (SecurityException e) {
    Exception e = MyExceptionReporter.handle(e);
}
```