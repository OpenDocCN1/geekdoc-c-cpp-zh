# Listing 2-1 (continued)

```
{
    System.out.println("Unknown host.");
    }
} while (doAgain());
}

private static boolean doAgain()
{
    System.out.println();
    String s;
    while (true)
    {
    System.out.print("Look up another? "
    + "(Y or N): ");
    s = sc.nextLine();
    if (s.equalsIgnoreCase("Y"))
    return true;
    else if (s.equalsIgnoreCase("N"))
    return false;
    }
}
```

The following paragraphs describe the key lines in this program:

+   -> 2 The InetAddress class lives in the java.net package, so an import statement is required to use it.
+   -> 11 This do loop lets the user look up as many host names as she wants. The loop ends in line 26, which calls the doAgain method to ask the user whether she wants to look up another host.
+   -> 14 This line gets the host name the user wants to look up and saves it in the string variable host.
+   -> 17 This statement creates an array variable named addresses whose type is InetAddress. In other words, this variable holds an array of Internet addresses. Then it calls the static getAllByName method of the InetAddress class, passing the host name entered in line 14 as the parameter. This method performs a DNS lookup on the host name and returns an array that contains all the Internet addresses for the name.
+   -> 19 An enhanced for loop is used to process each InetAddress object in the addresses array.
+   -> 20 This line calls the toString method to convert an Internet address to a string. The string returned by the toString method includes both the host name and the IP address.