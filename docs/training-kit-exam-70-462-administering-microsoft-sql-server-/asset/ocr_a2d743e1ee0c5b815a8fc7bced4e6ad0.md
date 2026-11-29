You can use Replication Monitor to configure alerts based on performance benchmarks. When a monitored value exceeds the benchmark, Replication Monitor displays an alert in the Status column for the subscription and the publication with which it synchronizes. You can also configure an alert to send an email or run a job. You can configure the alerts shown in Figure 7-25.

![](bbox=[0.17, 0.16, 0.62, 0.41])

# FIGURE 7-25 Replication alerts

Replication Monitor also provides performance-quality information for transactional replication and merge replication. To set a threshold, select the publication you will monitor, click the Warnings tab, choose the warning, and set the threshold value.

+   - For transactional replication performance, quality is determined on the basis of latency threshold, with possible values of Excellent (0–34 percent), Good (35%–59 percent), Fair (60–84 percent), Poor (85–99 percent), and Critical (exceeds latency threshold).
+   - For merge replication, Replication Monitor determines performance quality based on historical performance, with possible values of Excellent (151+ percent of historical performance), Good (76–150 percent), fair (26–75 percent), and poor (0–25 percent).

To configure an alert for a publication, on the Warnings tab, click Configure Alerts. Select the alert you will configure and click Configure. In the Alert Properties dialog box, shown in Figure 7-26, configure the properties of the alert. You learn more about configuring alerts in Chapter 11.

**MORE INFO REPLICATION MONITOR**

You can learn more about Replication Monitor at http://msdn.microsoft.com/en-us/library/ms151780(SQL.110).aspx.