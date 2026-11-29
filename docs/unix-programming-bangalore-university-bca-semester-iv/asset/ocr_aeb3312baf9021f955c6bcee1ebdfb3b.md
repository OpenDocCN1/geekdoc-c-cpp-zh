```
12 images/indigo.gif
12 images/flower.jpg
99
```

Displays the size of each file in the specified directory.

# **Example 2:** du -s images

1544 images

Displays the total disk space used by the specified directory.

# **Example 3:** du -h

84K

Displays the current folder capacity.

# **Example 4:** du -h file1.php

8.0K file1.php

Displays the storage capacity of file1.php.

# The Ulimit Command

The ulimit command provides control over resources available to the shell and its child processes. There are two limits, hard and soft limits, which can be set over a resource. Hard limits can be changed only by the superuser, whereas soft limits may be increased by users up to the value of the hard limit.

**The syntax for the ulimit command is as follows:**

```
*Syntax:* ulimit [options] [limits]
```

| Options | Description |
|---|---|
| -a | Displays all current limits. |
| -f | Specifies the maximum size of files created by the shell. |
| -u | Specifies the maximum number of processes available to a single user. |
| -v | Displays the maximum amount of virtual memory available to the shell. |
| -H | Specifies the hard limit. |
| -S | Explicitly specifies the soft limit. |