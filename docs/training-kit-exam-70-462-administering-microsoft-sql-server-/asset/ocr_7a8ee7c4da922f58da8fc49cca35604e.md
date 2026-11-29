![](bbox=[0.19, 0.06, 0.63, 0.38])

FIGURE 7-17 New Subscription Wizard

+   6. On the Distribution Agent Security page, click the ellipsis (...) and then enter the credentials the Distribution Agent process will use.
+   7. On the Synchronization Schedule page, choose Run Continuously for the Agent Schedule.
+   8. On the Initialize Subscriptions page, choose Immediately under Initialize When.
+   9. On the Wizard Actions page, choose Create The Subscription(s).
+   10. On the Complete The Wizard page, click Finish.

**MORE INFO** SNAPSHOT REPLICATION

You can learn more about snapshot replication at http://msdn.microsoft.com/en-us/library/ms151832(SQL.110).aspx.

# # Transactional Replication

Transactional replication is a suitable solution when you want changes to the publisher database to propagate to the subscriber databases as they occur. Transactional replication occurs in one direction, from the publisher to the subscriber. (Peer-to-peer transactional replication is a different form of replication.) The Database Engine initiates transactional replication by creating a snapshot of the data you want to replicate and applying that snapshot to the subscriber. Transactional replication is suitable in the following scenarios:

+   - Subscribers must apply incremental changes to data very soon after they are applied at the publisher.