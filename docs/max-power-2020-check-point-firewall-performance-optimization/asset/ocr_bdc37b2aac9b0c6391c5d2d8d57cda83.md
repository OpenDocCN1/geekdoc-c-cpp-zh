Optimization of Threat Prevention policy layers is covered in Chapter 10, while HTTPS Inspection policies are covered in Chapter 11.

# Column-based Matching & Early Drop

A major improvement from the traditional “top-down, first-fit” method of finding a rulebase match was extended to practically all policy layer types in the R80.10+ firewall code. Instead of stepping through rules sequentially one-by-one trying to find a match (and taking the first match found), Column-based Matching excludes all rules that cannot possibly match the candidate traffic based on the values in various rulebase columns first, then finds a match in the “survivors” with an Accept/Allow action.

Rather than bogging down in the details of how this relatively new Column-based Matching algorithm works, we will simply use it to shape our policy recommendations. This new rulebase matching technique works just fine with both Ordered and Unified/Inline layers. Detailed documentation concerning Column-based Matching was still pretty scant at press time; see this CheckMates thread for the latest information available: Unified Policy Column-based Rule Matching.

# “Any” is the Enemy

Let’s cut to the chase right now when it comes to optimizing Column-based Matching: Avoid using “Any” in the Source, Destination & Service fields in as many policy layer rules as possible, but most especially in the Destination column. In the prior section we briefly discussed “Column-based Matching” of rules, which essentially excludes certain rules in a policy from consideration prior to locating a matching rule. As policies grow larger and larger, the overhead expended by the firewall to find a match solely using the traditional “top-down, first-fit” method of policy rule matching increases. SecureXL Session Rate Acceleration (covered later in this chapter) tries to combat this ever-increasing impact, by forming Accept Templates in an attempt to avoid as many rule