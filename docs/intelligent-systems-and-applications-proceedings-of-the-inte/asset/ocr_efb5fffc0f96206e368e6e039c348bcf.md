![](bbox=[0.26, 0.08, 0.74, 0.5])

Fig. 7 Feature Matching and Ranking flowchart

# ## 4 Experimental results

# ### 4.1 Experimental Setup

For retrieval performance evaluation, five test videos with different complexity downloaded from BBC ecological videos (5 scenes and 50 clips), including forest, desert, ocean, penguins, parrots, are adopted. The development platform is Microsoft Visual Studio 2008 and the programs are implemented with C/C++ language. The value, K, is set to be 200 from experimental results.

To evaluate the retrieval performance, Precision Rate and Recall Rate are adopted. The hit curve of Precision vs. Recall rates, or PR hit curve, is plotted for evaluation.

The precision rate is the ratio of the number of correctly searched results to the number top-ranked similarity images retrieved for assessment, and the recall rate refers to the ratio of the number of correct search result to the number of all the same category samples. Higher precision and recall rates means higher retrieval efficiency. The precision and recall rates can be calculated by (4-1) and (4-2), respectively, as

Precision=\(\frac{\text{correct search image number}}{\text{total search result image number}}\) (4-1)