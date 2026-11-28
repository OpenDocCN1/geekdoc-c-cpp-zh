```
// Class IPAddressList remains unchanged
class PrintableIPAddressList {
    private final IPAddressList ips;

    public PrintableIPAddressList(IPAddressList list) {
        this.ips = list;
    }

    public synchronized void addIPAddress(InetAddress address) {
        ips.addIPAddress(address);
    }

    public synchronized void addAndPrintIPAddresses(InetAddress address) {
        addIPAddress(address);
        InetAddress[] ia =
        // (InetAddress[]) ips.getList().toArray(new InetAddress[0]);
        ...
    }
}
```

In this case, composition allows the PrintableIPAddressList class to use its own intrinsic lock independent of the underlying list class's lock. The underlying collection lacks a requirement for thread-safety because the PrintableIPAddressList wrapper prevents direct access to its methods by publishing its own synchronized equivalents. This approach provides consistent locking even when the underlying class changes its locking policy in the future [Goetz 2006a].

# Risk Assessment

Using client-side locking when the thread-safe class fails to commit to its locking strategy can cause data inconsistencies and deadlock.

| Rule | Severity | Likelihood | Remediation Cost | Priority | Level |
| :--- | :--- | :--- | :--- | :--- | :--- |
| LCK11-J | low | probable | medium | P4 | L3 |

# Bibliography

+   - [API 2006] Class Vector, Class WeakReference, Class ConcurrentHashMap<K, V>
+   - [JavaThreads 2004] 8.2, Synchronization and Collection Classes
+   - [Goetz 2006a] 4.4.1, Client-side Locking; 4.4.2, Composition; and 5.2.1, ConcurrentHashMap
+   - [Lee 2009] Map & Compound Operation