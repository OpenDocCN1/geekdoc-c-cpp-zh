![](bbox=[0.13, 0.08, 0.89, 0.25])

Fig. 1. Original architecture for RIA design.

Fig. 2 is the proposed new architecture for RIA design. By combining and compressing a page's resources including static pictures, css and js files into an archive in the server side, the number of requests for a page view preparation can be reduced to almost just one. The saving of requests implies less Internet communication and hence client gets better RIA response.

![](bbox=[0.13, 0.4, 0.89, 0.62])

Fig. 2. New solution for RIA design.

# ## 3 Results and Conclusion Remarks

Based on the proposed new design, we have done some experiments. Three sample pages are selected as the targets. These three different pages can represent the most common patterns appearing in our company's RIA services.

Fig. 3 shows the average elapse time for issuing requests to the three pages in ten experiments. The first observation is that the performance for the new design is much more stable than the original design since the variation in new design is only 0.2 seconds while it is around 0.7 seconds for the original design. The reason behind this is due to fewer requests and hence less network communications.