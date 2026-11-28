# # Risk Assessment

Allowing untrusted code to load classes enables untrusted code to replace benign classes with Trojan classes.

| Rule | Severity | Likelihood | Remediation Cost | Priority | Level |
| :--- | :--- | :--- | :--- | :--- | :--- |
| SEC03-J | high | probable | medium | P12 | L1 |

# ## Related Guidelines

Secure Coding Guidelines for the Java Programming Language, Version 3.0 Guideline 6-3. Safely invoke standard APIs that bypass SecurityManager checks depending on the immediate caller's class loader

# ## Bibliography

+   - [CVE 2011] CVE-2009-0783
+   - [Gong 2003] Section 4.3.2, Class Loader Delegation Hierarchy
+   - [JLS 2005] §4.3.2, The Class Object
+   - [Tomcat 2009] Bug ID 29936, API Class org.apache.tomcat.util.digest.Digester, Security fix in v 6.0.20

# ## SEC04-J. Protect sensitive operations with security manager checks

Sensitive operations must be protected by security manager checks.

# ## Noncompliant Code Example

This noncompliant code example instantiates a Hashtable and defines a removeEntry() method to allow the removal of its entries. This method is considered sensitive, perhaps because the hash table contains sensitive information. However, the method is public and nonfinal, which leaves it exposed to malicious callers.

```
class SensitiveHash {
    Hashtable<Integer,String> ht = new Hashtable<Integer,String>();
    public void removeEntry(Object key) {
        ht.remove(key);
    }
}
```