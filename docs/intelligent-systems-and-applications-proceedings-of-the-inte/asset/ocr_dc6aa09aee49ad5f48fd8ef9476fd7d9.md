The second observation is that the original design took averagely almost twice of time to finish a page view presentation when comparing with the new design. In other words, the overhead of network requests is about 50% of a web page presentation.

![](bbox=[0.103, 0.153, 0.846, 0.436])

Fig. 3. Elapse time for issuing the requests.

Fig. 4 shows the average performance improvement for the three target pages in the experiments. Type 1 page demonstrates the best performance improvement up to 55% while Type 3 page's improvement is the worst but still larger than 33%. In other words, the new design can really improve our company's web services. However, the following two issues require more attentions:

+   - When resources contain large files.
+     With the new design, the single archive becomes huge and it may take lots of time to download. Even though the number of requests is reduced, the response time of the target page may be increased dramatically. To fix this issue, large files are not embedded into the archive. In fact, handling these large resources independently can improve page presentation efficiency.

+   - When resources contain too many files.
+     When too many resources are archived into a single file, it takes time to download and prepare. A better design is to separate these resources into several archives. Each archive contains related resources only.

With these experiments and above discussions, we believe the proposed new architecture can be adopted by our next web application development project.