The sk pointer is initialized to tun->sk before checking if tun is a null pointer. Because null pointer dereferencing is undefined behavior, the compiler (GCC in this case) can optimize away the if (!tun) check because it is performed after tun->sk is accessed, implying that tun is non-null. As a result, this noncompliant code example is vulnerable to a null pointer dereference exploit, because null pointer dereferencing can be permitted on several platforms, for example, by using mmap (2) with the MAP_FIXED flag on Linux and Mac OS X, or by using the shmat () POSIX function with the SHM_RND flag [Liu 2009].

# 4.4.6 Compliant Solution

This compliant solution eliminates the null pointer dereference by initializing sk to tun->sk following the null pointer check:

```
static unsigned int tun_chr_poll(struct file *file, poll_table
*wait) {
    struct tun_file *tfile = file->private_data;
    struct tun_struct *tun = __tun_get(tfile);
    struct sock *sk;
    unsigned int mask = 0;

    if (!tun)
        return POLLERR;

    sk = tun->sk;

    /* The remaining code is omitted because it is unchanged... */
}
```

# 4.4.7 Risk Assessment

Dereferencing a null pointer is undefined behavior, typically abnormal program termination. In some situations, however, dereferencing a null pointer can lead to the execution of arbitrary code [Jack 2007, van Sprundel 2006]. The indicated severity is for this more severe case; on platforms where it is not possible to exploit a null pointer dereference to execute arbitrary code, the actual severity is low.

| Rule | Severity | Likelihood | Remediation Cost | Priority | Level |
| :--- | :--- | :--- | :--- | :--- | :--- |
| EXP34-C | High | Likely | Medium | P18 | L1 |

# 4.4.8 Related Guidelines

| CERT Oracle Secure Coding Standard for Java | EXP01-J. Do not use a null in a case where an object is required |