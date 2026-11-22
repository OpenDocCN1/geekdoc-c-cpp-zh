```
SNMP                                         OFF
Listener Parameter File  C:\app\oracledba\product\12.1.0\dbhome_1\network\...
Listener Log File    C:\app\oracledba\diag\tnslsnr\betawin\listener\alert\...
Listening Endpoints Summary...
(DESCRIPTION=(ADDRESS=(PROTOCOL=ipc)(PIPENAME=\\.\pipe\EXTPROC1521ipc)))
(DESCRIPTION=(ADDRESS=(PROTOCOL=tcp)(HOST=mclaughlin12c)(PORT=1521)))
(DESCRIPTION=(ADDRESS=(PROTOCOL=tcps)(HOST=mclaughlin12c)(PORT=5500)))
Services Summary...
Service "CLRExtProc" has 1 instance(s).
Instance "CLRExtProc", status UNKNOWN, has 1 handler(s) for this service...
Service "orcl" has 1 instance(s).
Instance "orcl", status READY, has 1 handler(s) for this service...
Service "orclXDB" has 1 instance(s).
Instance "orcl", status READY, has 1 handler(s) for this service...
Service "pdborcl" has 1 instance(s).
Instance "orcl", status READY, has 1 handler(s) for this service...
Service "video2mall" has 1 instance(s).
Instance "orcl", status READY, has 1 handler(s) for this service...
The command completed successfully
```

You can stop the service by using

```
lsnrctl stop
```

You can restart the service by using

```
lsnrctl start
```

After stopping and starting the listener, you should check if you can make a network connection from your user account to the listener. This is very similar to the idea of a network ping operation, except you are pinging the Oracle Net8 connection layer. You use the tnsping utility to verify an Oracle Net8 connection, as follows:

```
tnsping orcl
```

You should see the following type of return message but with a real hostname as opposed to the substituted hostname value, provided you haven't changed the default network port number:

```
C:\>tnsping orcl
```

```
TNS Ping Utility for 64-bit Windows: Version 12.1.0.0.2 on 05-MAY-2013
Copyright (c) 1997, 2012, Oracle.  All rights reserved.

Used parameter files:
C:\app\oracledba\product\12.1.0\dbhome_1\network\admin\sqlnet.ora


Used TNSNAMES adapter to resolve the alias
Attempting to contact (DESCRIPTION = (ADDRESS = (PROTOCOL = TCP)
(HOST = hostname) (PORT = 1521)) (CONNECT_DATA = (SERVER = DEDICATED)
(SERVICE_NAME = orcl)))
OK (30 msec)
```