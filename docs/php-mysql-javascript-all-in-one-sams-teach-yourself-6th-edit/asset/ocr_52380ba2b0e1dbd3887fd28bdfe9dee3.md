# LISTING C.4 Disabling Per-Directory Configuration Files

```
<Directory />
AllowOverride none
</Directory>.
```

# Apache Log Files

Apache includes two log files by default. The access_log file is for tracking client requests. The error_log file is for recording important events, such as errors or server restarts. These files don’t exist until you start Apache the first time. The names of the files are access.log and error.log on Windows platforms.

# The access_log File

When a client requests a file from the server, Apache records several parameters associated with the request, including the IP address of the client, the document requested, the HTTP status code, and the current time. Listing C.5 shows an example of access_log entries.

# LISTING C.5 access_log Entries

```
127.0.0.1 - - [26/Jun/2017:20:12:18 -0700] "GET / HTTP/1.1" 200 44
127.0.0.1 - - [26/Jun/2017:20:12:18 -0700] "GET /favicon.ico HTTP/1.1" 404 209
```

# The error_log File

The error_log file includes error messages, startup messages, and any other significant events in the life cycle of the server. This is the first place to look when you have a problem with Apache. Listing C.6 shows an example of error_log entries.

# LISTING C.6 error_log Entries

```
Starting the Apache 2.4 service [The Apache2.4 service is running.]
Apache/2.4.26 (Unix) configured -- resuming normal operations
[Mon Jun 26 20:29:34 2017] [notice] Server built: Jun 26 2017 19:56:22
[Mon Jun 26 20:29:34 2017] [notice] Parent: Created child process 3504
[Mon Jun 26 20:29:35 2017] [notice] Child 3504: Child process is running
[Mon Jun 26 20:29:35 2017] [notice] Child 3504: Acquired the start mutex.
```

# Additional Files

The httpd.pid file contains the process ID of the running Apache server. You can use this number to send signals to Apache manually, as described in the next section. The scoreboard file, which is found to Linux/Unix Apache installations, is used by the process-based MPMs to communicate with their children. In general, you do not need to worry about these files.