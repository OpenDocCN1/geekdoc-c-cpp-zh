# Role Switching and Failover

Depending on the mode that the mirrored session is configured to use, three types of role switching are available:

+   Manual failover Manual failover is available if the mirroring session is configured in high-safety mode, shown in Figure 7-7. You can initiate manual failover when the mirroring session is synchronized. Database administrators often perform manual failover when they need to apply updates or service packs that require a restart.

+   Automatic failover If a witness is present and the mirroring session is configured for high-safety mode, automatic failover can occur when the witness and mirror are still connected, but the principal server cannot be contacted.

+   Forced service (with possible data loss) Forced service can be used in high-safety mode when no witness is present or in high-performance mode. In this mode, the administrator forces the mirror to become the principal when the original principal instance becomes unavailable.

![](bbox=[0.192, 0.37, 0.6, 0.475])

FIGURE 7-7: Manual failover

You can trigger manual failover by clicking the Failover button on the Mirroring page of the mirrored database properties on the primary server. You can also trigger manual failover by using the ALTER DATABASE statement with the SET PARTNER FAILOVER option. For example, to trigger manual failover of the AdventureMirror database, execute the following statement on the principal instance:

```
USE master;
ALTER DATABASE AdventureMirror SET PARTNER FAILOVER;
```

Automatic failover can occur under the following conditions:

+   The mirroring session is configured for high-safety mode and has a witness.

+   The mirror is in a synchronized state.

+   The principal instance is unavailable while the mirror and witness instances retain quorum. If all instances lose communication, automatic failover will not occur even if the witness and the mirror reestablish communication.