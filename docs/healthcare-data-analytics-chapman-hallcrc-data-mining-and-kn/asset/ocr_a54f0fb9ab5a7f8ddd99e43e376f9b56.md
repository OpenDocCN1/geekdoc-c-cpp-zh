![](bbox=[0.21, 0.06, 0.77, 0.21])

FIGURE 15.4: Link Attack Diagram. Source: http://www.hhs.gov/ocr/privacy/hipaa/understanding/coveredentities/De-identification/guidance.html

Generalization and suppression techniques alleviate the disclosure risks that may arise from linking attacks [51, 54]. Generalization replaces a value with a less specific but semantically consistent value. For example, a zip code can be generalized into city or county. On the other hand, suppression replaces a value to a non-informative value, e.g., 70512 → *. In Figure 15.5, we demonstrated two types of generalization: city-level generalization, and three-digit zip code generalization by removing the last two digits. Parkland Memorial Hospital is located in Dallas, and of course, most of the patients live in Dallas (the zip codes of Dallas start with 752). As can be seen, the Dallas population is shown as the peaks on both bar charts. We are, however, more interested in low-count categories such as Waco and 761** (high-risk values).

Even if identifiable variables, such as name or social security number, are removed from a dataset, a certain combination of variables can be unique, and this may potentially lead to privacy breach incidents. From the suppression example, there is only one female who lives in 761** (suppressed zip code). The city-level generalized dataset is not an exception; the dataset also shows only one male in Waco. With the city-level generalized data, an attacker can easily identify who this male in Waco is, and how much this person paid for his hospital charges. As can be seen, data uniqueness may arise from a set of seemingly non-private variables. Dale-nius (1986) formally defined the set of such variables as “quasi-identifier.”

![](bbox=[0.11, 0.6, 0.89, 0.81])

FIGURE 15.5: Generalization of the zip code from the Texas inpatient dataset.