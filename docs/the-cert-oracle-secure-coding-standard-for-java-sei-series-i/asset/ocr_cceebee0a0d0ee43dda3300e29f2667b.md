# Related Guidelines

+   - CERT C Secure Coding Standard FIO04-C. Detect and handle input and output errors
+   - CERT C++ Secure Coding Standard FIO04-CPP: Detect and handle input and output errors

# Bibliography

+   - [API 2006] File.delete()
+   - [J2SE 2011] Files.delete()
+   - [Seacord 2005] Chapter 7, File I/O

# FIO03-J. Remove temporary files before termination

Temporary files can be used to

+   - share data between processes.
+   - store auxiliary program data (for example, to preserve memory).
+   - construct and/or load classes, JAR files, and native libraries dynamically.

Programmers frequently create temporary files in directories that are writable by everyone; examples include /tmp and /var/tmp on POSIX and C:\TEMP on Windows. Files in such directories may be purged regularly, such as every night or during reboot. However, an attacker who has access to the local file system can exploit operations on files in shared directories when those files are created insecurely or remain accessible after use. For example, an attacker who can both predict the name of a temporary file and change or replace that file can exploit a TOCTOU race condition to cause a failure in creating the temporary file from within program code or to cause the program to operate on a file determined by the attacker. This exploit is particularly dangerous when the vulnerable process is running with elevated privileges because the attacker can operate on any file accessible by the vulnerable process. On multiuser systems, a user can also be tricked by an attacker into unintentionally operating on his or her own files. Consequently, temporary file management must comply with rule FIO00-J.

Many programs that create temporary files attempt to give them unique and unpredictable file names. This is a common attempt at mitigating the risk of creating a file in an insecure or shared directory. If the file name is predictable, an attacker could guess or predict the name of the file to be created and could create a link with the same name to a normally inaccessible file. However, when temporary files are created in a secure directory, an attacker cannot tamper with them. Consequently, the need for unpredictable names is eliminated.

Temporary files are files and consequently must conform to the requirements specified by other rules governing operations on files, including rules FIO00-J and FIO01-J. Furthermore,