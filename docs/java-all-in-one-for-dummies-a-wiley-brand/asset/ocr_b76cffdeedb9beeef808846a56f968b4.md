Here are a few additional points about this class:

+   - This class doesn't have a constructor. Instead, the normal way to create it is to call one of its static methods, such as getByName.
+   - The isReachable, getAllByName, and getByName methods throw exceptions.
+   - Several of these methods perform DNS queries to determine their return values. These methods use the DNS server configured for your system to perform these queries.
+   - This class is part of the java.net package, so any program that uses it must import either java.net.InetAddress or java.net.*.

# A program that looks up host names

Listing 2-1 presents a program that uses the InetAddress class to look up the IP addresses associated with any given host name. This program uses the getAllByName method of the InetAddress class to do this lookup. Here's a sample of what this handy little program can do:

```
Welcome to the IP lookup application.

Enter a host name: www.wiley.com
www.wiley.com/208.215.179.146

Look up another? (Y or N) y

Enter a host name: www.dummies.com
www.dummies.com/208.215.179.139

Look up another? (Y or N) y

Enter a host name: www.amazon.com
www.amazon.com/72.21.215.232

Look up another? (Y or N) n
```

Note that your output will vary, as the IP address for any of these websites may change at any time.

As you can see, this program prompts the user for a host name. Then it looks up the IP addresses for the host name, displays the results, and asks the user whether he wants to look up another host.