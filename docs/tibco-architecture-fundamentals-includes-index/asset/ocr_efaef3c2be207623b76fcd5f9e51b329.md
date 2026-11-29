![](bbox=[0.16, 0.08, 0.86, 0.14])

Figure 11-6: Newspaper Example Architecture Pattern

# In-Only Example and Implementation Options

The In-Only example from the newspaper is the news source sending a news tip to the newspaper (Figure 11-7). Here the news source invokes a receiveTip() operation provided by the newspaper's service interface.

If you were to implement both the news source and the newspaper as ActiveMatrix components and indicate the news source's reference of the newspaper's service, the result would be a design similar to that shown in Figure 11-8.

For this design you have four transportation options in ActiveMatrix:

+   - SOAP over HTTP
+   - SOAP over JMS

![](bbox=[0.24, 0.55, 0.82, 0.77])

Figure 11-7: Send Tip Process

![](bbox=[0.33, 0.83, 0.73, 0.93])

Figure 11-8: ActiveMatrix Design for Send Tip Process