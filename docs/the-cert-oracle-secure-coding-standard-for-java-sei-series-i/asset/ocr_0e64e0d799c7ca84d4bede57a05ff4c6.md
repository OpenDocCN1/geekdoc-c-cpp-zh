# Related Guidelines

MITRE CWE CWE-625. Permissive regular expression

# Bibliography

+   [Tutorials 08] Regular Expressions

+   [CVE 05] CVE-2005-1949

# IDS09-J. Do not use locale-dependent methods on locale-dependent data without specifying the appropriate locale

Using locale-dependent methods on locale-dependent data can produce unexpected results when the locale is unspecified. Programming language identifiers, protocol keys, and HTML tags are often specified in a particular locale, usually Locale.ENGLISH. It may even be possible to bypass input filters by changing the default locale, which can alter the behavior of locale-dependent methods. For example, when a string is converted to uppercase, it may be declared valid; however, changing the string back to lowercase during subsequent execution may result in a blacklisted string.

Any program which invokes locale-dependent methods on untrusted data must explicitly specify the locale to use with these methods.

# Noncompliant Code Example

This noncompliant code example uses the locale-dependent String.toUpperCase() method to convert an HTML tag to uppercase. While the English locale would convert “title” to “TITLE,” the Turkish locale will convert “title” to “T?TLE,” where “?” is the Latin capital letter “I” with a dot above the character [API 2006].

```
"title".toUpperCase();
```

# Compliant Solution (Explicit Locale)

This compliant solution explicitly sets the locale to English to avoid unexpected results.

```
"title".toUpperCase(Locale.ENGLISH);
```

This rule also applies to the String.equalsIgnoreCase() method.