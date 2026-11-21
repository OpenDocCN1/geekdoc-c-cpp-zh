graduation requirements. Then, starting with the flat prior, the posterior distribution is \(P(\theta|x=15) = \text{Beta}(15+1, 1+53-15) = \text{Beta}(16, 39)\), which matches the two-step answer.

Sequential data are important in a wide range of applications, including the following:

+   Clinical trials, where data from new patients arrive at different times. Rather than waiting for the end of a multiyear trial to analyze all data, the Food and Drug Administration mandates that the data be analyzed periodically. If a new drug or treatment appears to be harming patents, the trial may be stopped early. A trial may be stopped early because the new drug is convincingly better than anything else available, though this is rare because the FDA also wants enough data to look for adverse side effects.

+   Google continuously updates its algorithms for producing search results.

+   Google Web Optimizer (GWO), described in Section 8.3, reports results to web site owners on demand using the latest data.

Bayesian analysis offers substantial advantages in these situations. Frequentist testing suffers from multiple testing—if you do a significance test many times, each at the 5% level, and keep collecting new data, then eventually a test will come out significant, even when the null hypothesis is true. To compensate for that, frequentist clinical trials must be designed and analyzed with special software that calculates how to adjust critical values and \(P\)-values due to sequential testing. (One of the authors worked on such software, \(S+SeqTrial\); it is complicated and expensive.)

In contrast, Bayesian analysis may be performed as often as desired. Say that we are interested in the difference between \(\theta\) values for the treatment and control groups (\(\theta_t - \theta_c\)). Say that a difference of 0.03 would be important in practice. We might stop a trial whenever there is a high probability of an improvement that large, say, \(P(\theta_t - \theta_c > 0.03) \ge 80\%\).

Bayesian analysis also offers advantages in multiple-arm trials,\(^1\) when three or more things are being compared.

+   In clinical trials, instead of just one treatment arm and a control arm, there may be multiple treatment arms at different levels of a drug, or perhaps using combinations of drugs.

+   In Google Web Optimizer, web site owners can test multiple arms (different versions of their page) simultaneously, using different combinations of graphics and text content.

For example, a web site owner may choose to stop the experiment if there is a 60% probability that a particular version of the page is better than all other versions

\(^1\)The terminology comes from casinos with multi-armed bandits, slot machines with more than one arm— you get to choose which arm to pull to lose your money.