# Table 5.8: deFinietti attack: quasi-identifier table (QIT)

| Rec# | Smoker? | GroupID |
|---|---|---|
| 1 | Y | 1 |
| 2 | Y | 1 |
| 3 | N | 2 |
| 4 | N | 2 |
| 5 | Y | 3 |
| 6 | N | 3 |
| 7 | Y | 4 |
| 8 | Y | 4 |
| 9 | N | 5 |
| 10 | N | 5 |
| 11 | Y | 6 |
| 12 | N | 6 |

Source: [138] ©(2009) Association for Computing Machinery, Inc. Reprinted by permission.

# Example 5.2

Tables 5.8 and 5.9 show a pair of anatomized tables, where the quasi-identifier (Smoker?) and the sensitive attribute (Disease) are de-associated by the GroupID. Each group has size 2. Let's assume an adversary wants to predict the disease of Rec#11. According to the random worlds model (which is the way the adversary reasons), the probability of Rec#11 to have cancer is 50% because group 6 contains two records and one of them has cancer disease. However, Kifer claims that it is appropriate to model the adversary using random worlds model. By observing the anonymized data, an adversary can learn whenever a group contains a smoker (groups 1, 3, 4, and 6), the group also contains a cancer. Also, a group with no smoker (groups 2 and 5) has no cancer. Given the correlation between smoker and cancer in the tables, the probability that Rec#12 has cancer should be less than 0.5, therefore Rec#11 is more likely to have cancer. The probability of Rec#12 having cancer and Rec#11 having no disease is approximately 0.16, which is significantly lower than the random worlds estimate.

Kifer calls this class of attack as deFinietti attack because the attacking algorithm is based on the deFinietti's representation theorem to predict the sensitive attribute of a victim.

# 5.5.3 Corruption Attack

Many previously discussed privacy models that thwart record linkages and attribute linkages in Chapters 5.1 and 5.2 assume that the background knowledge of an adversary is limited to the QID attributes, and the adversary uses