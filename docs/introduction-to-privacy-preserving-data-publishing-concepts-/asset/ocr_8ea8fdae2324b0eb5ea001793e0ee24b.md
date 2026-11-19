observable to an adversary and may be used in X for linking attacks. There is no notion of a fixed QID as in the other works.

# ## 2.3 Table Linkage Model

Both record linkage and attribute linkage assume that the adversary already knows the victim's record is in the released table T. However, in some cases, the presence (or the absence) of the victim's record in T already reveals the victim's sensitive information. Suppose a hospital releases a data table with a particular type of disease. Identifying the presence of the victim's record in the table is already damaging. A table linkage occurs if an adversary can confidently infer the presence or the absence of the victim's record in the released table. The following example illustrates the privacy threat of a table linkage.

# ### Example 2.8

Suppose the data holder has released a 3-anonymous patient table T (Table 2.4). To launch a table linkage on a target victim, for instance, Alice, on T, the adversary is presumed to also have access to an external public table E (Table 2.5) where T ⊆ E. The probability that Alice is present in T is 4/5 = 0.8 because there are 4 records in T (Table 2.4) and 5 records in E (Table 2.5) containing (Artist, Female, [30-35)). Similarly, the probability that Bob is present in T is 3/4 = 0.75.

# ### $\delta$-Presence

To prevent table linkage, Ercan Nergiz et al. [176] propose to bound the probability of inferring the presence of any potential victim's record within a specified range $\delta = (\delta_{min}, \delta_{max})$. Formally, given an external public table E and a private table T, where $T \subseteq E$, a generalized table $T'$ satisfies $(\delta_{min}, \delta_{max})$-presence if $\delta_{min} \le P(t \in T|T') \le \delta_{max}$ for all $t \in E$. $\delta$-presence can inadvertently prevent record and attribute linkages because if the adversary has at most 6% of confidence that the target victim's record is present in the released table, then the probability of a successful linkage to her record and sensitive attribute is at most 6%. Though $\delta$-presence is a relatively "safe" privacy model, it assumes that the data holder has access to the same external table E as the adversary does. This may not be a practical assumption in some situations.