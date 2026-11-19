| Job | Sex | Age | Disease |
|---|---|---|---|
| Professional | Male | 35-40 | Hepatitis |
| Professional | Male | 35-40 | Hepatitis |
| Professional | Male | 35-40 | HIV |
| Artist | Female | 30-35 | Flu |
| Artist | Female | 30-35 | HIV |
| Artist | Female | 30-35 | HIV |
| Artist | Female | 30-35 | HIV |

| Name | Job | Sex | Age |
|---|---|---|---|
| Alice | Artist | Female | 30-35 |
| Bob | Professional | Male | 35-40 |
| Cathy | Artist | Female | 30-35 |
| Doug | Professional | Male | 35-40 |
| Emily | Artist | Female | 30-35 |
| Fred | Professional | Male | 35-40 |
| Gladys | Artist | Female | 30-35 |
| Henry | Professional | Male | 35-40 |
| Irene | Artist | Female | 30-35 |

**Example 2.2**

Table 2.4 shows a 3-anonymous table by generalizing QID = {Job, Sex, Age} from Table 2.2 using the taxonomy trees in Figure 2.1. It has two distinct groups on QID, namely (Professional, Male, [35-40)) and (Artist, Female, [30-35)). Since each group contains at least 3 records, the table is 3-anonymous. If we link the records in Table 2.3 to the records in Table 2.4 through QID, each record is linked to either no record or at least 3 records in Table 2.4.

The k-anonymity model assumes that QID is known to the data holder. Most works consider a single QID containing all attributes that can be potentially used in the quasi-identifier. The more attributes included in QID, the more protection k-anonymity would provide. On the other hand, this also implies more distortion is needed to achieve k-anonymity because the records in a group have to agree on more attributes. To address this issue, Fung et al. [95, 96] allow the specification of multiple QIDs, assuming that the data holder knows the potential QIDs for record linkage. The following example illustrates the use of this specification.

**Example 2.3**

The data holder wants to publish a table T(A,B,C,D,S), where S is the sensitive attribute, and knows that the data recipient has access to previously