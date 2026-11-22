# Oracle Network Tracing

Sometimes you’ll need to trace what’s happening in the Oracle portion of the network communication stack. You do that by configuring the sqlnet.ora file. It is possible to set four levels of tracing: Oracle Worldwide Support (16), Administration (10), User (4), and Tracing Off (0).

When you add the following parameters to the sqlnet.ora file, you generate a server-side network trace file:

```
trace_level_server = 10
trace_file_server = server.trc
trace_directory_server = <path_to_trace_dir>
```

The trace_level_server value designates the desired level of tracing. The setting shown (10) here provides values at the local administrator level.

An alternative to server-side tracing is client-side tracing, which can be accomplished by adding a parameter to the sqlnet.ora file, like this:

```
trace_level_client = 10
trace_unique_client = on
trace_file_client = sqlnet.trc
trace_directory_client = <path_to_trace_dir>
```

Network tracing is a valuable tool when you’re debugging your application stack. You might likewise need to debug the processing instruction sets, and that is included in the “Conditional Compilation Statements” section in Chapter 5.

# Creating a PDB Oracle User

Creating a PDB user is also synonymous with creating a pluggable database or schema. The substantial difference between a container and pluggable database user are

+   A CDB user name must start with a c## prefice. After the c## prefice, a CDB user name includes letters, underscores, and numbers. Container database users are created in the CDB, which means their information is stored in the container’s data catalog. The CDB sys or system user or a privileged user-defined CDB user can change the password of a CDB user.

+   A PDB user name may start with a letter and include letters, underscores, and numbers. A pluggable database is an ADMIN user who is created when you define the PDB. The PDB is the only repository for pluggable database users. The container database sys and system users can’t change pluggable users by default, unless you use the ALTER SESSION statement to set the container as a PDB. Only the pluggable sys, system, and ADMIN pluggable users can change the status or password of the pluggable user.