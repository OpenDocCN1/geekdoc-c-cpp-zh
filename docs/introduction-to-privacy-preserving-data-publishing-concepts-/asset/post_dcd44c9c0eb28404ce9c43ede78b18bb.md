
### Table 10.7: Raw data \( T_1 \)

| Rec ID | Age | Salary | Surgery |
| :--- | :--- | :--- | :--- |
| 1 | 31 | 22K | Transgender |
| 2 | 32 | 24K | Plastic |
| 3 | 34 | 25K | Vascular |
| 4 | 33 | 35K | Urology |
| 5 | 51 | 30K | Vascular |
| 6 | 46 | 37K | Urology |
| 7 | 47 | 43K | Transgender |
| 8 | 50 | 45K | Vascular |
| 9 | 53 | 36K | Urology |
| 10 | 62 | 43K | Transgender |
| 11 | 66 | 44K | Urology |

### Table 10.8: 2-anonymous and 2-diverse \( R_1 \)

| Rec ID | Age | Salary | Surgery |
| :--- | :--- | :--- | :--- |
| 1 | 31-32 | 22K-24K | Transgender |
| 2 | 31-32 | 22K-24K | Plastic |
| 3 | 33-34 | 28K-35K | Vascular |
| 4 | 33-34 | 28K-35K | Urology |
| 5 | 46-51 | 30K-37K | Vascular |
| 6 | 46-51 | 30K-37K | Urology |
| 7 | 47-53 | 36K-45K | Transgender |
| 8 | 47-53 | 36K-45K | Vascular |
| 9 | 47-53 | 36K-45K | Urology |
| 10 | 62-66 | 43K-44K | Transgender |
| 11 | 62-66 | 43K-44K | Urology |

## 10.3.1 Privacy Threats

### Example 10.11

A hospital wants to periodically, say every three months, publish the current patient’s records. Let \( T_1 \) (Table 10.7) be the raw data of the first release. Rec ID is for discussion only, not for release. QID = {Age, Salary} and Surgery is sensitive. The hospital generalizes \( T_1 \) and publishes \( R_1 \) (Table 10.8). Then, during the next three months, records # 2, 3, 6, 8, and 10 are deleted, and new records # 12-16 are added. The updated raw data table \( T_2 \) is shown in Table 10.9, where the new records are bolded. The hospital then generalizes \( T_2 \) and publishes a new release \( R_2 \) (Table 10.10). Though both \( R_1 \) and \( R_2 \) are individually 2-anonymous and 2-diverse, an adversary can still identify the sensitive value of some patients.

Suppose an adversary has targeted a victim, Annie, and knows that Annie is 31 years old and has salary 22K as background knowledge. Based on generalized \( R_1 \), the adversary can determine that Annie’s received surgery is either _Transgender_ or _Plastic_ because records # 1 and 2 are the only records matching the background knowledge. Based on the generalized \( R_2 \), the adversary can determine that Annie’s received surgery is either _Transgender_ or _Urology_. Thus, by combining the aforementioned knowledge, the adversary can correctly infer that Annie’s received surgery is _Transgender_.

The above illustrated privacy threats cannot be resolved by generalizations because the value _Plastic_ is absent in \( T_2 \); therefore, the adversary can infer that Annie’s received surgery is _Transgender_ no matter how \( T_2 \) is generalized. This problem is called _critical absence_ [251].

One naive solution to tackle the problem of critical absence is to let the deleted records remain in the subsequent releases and use them to distort the inferences by the adversary. Yet, this strategy implies that the number of records increases monotonically in every release while many records are no longer relevant for that period of time. Also, keeping the deleted records may not necessarily provide the privacy guarantee as expected if an adversary is aware of the records’ deletion timestamps [251].

## 10.3.2 *m*-invariance

To address both record insertions and deletions in this dynamic data re-publishing model, Xiao and Tao [251] propose a privacy model called _m-invariance_. A sequence of releases \( R_1, \dots, R_p \) is _m_-invariant if (1) every _qid_ group in any \( R_i \) contains at least _m_ records and all records in _qid_ have different sensitive values, and (2) for any record _r_ with published lifespan \( [x, y] \) where \( 1 \le x, y \le p \), \( qid_x, \dots, qid_y \) have the same set of sensitive values where \( qid_x, \dots, qid_y \) are the generalized _qid_ groups containing _r_ in \( R_x, \dots, R_y \). The rationale of _m_-invariance is that, if a record _r_ has been published in \( R_x, \dots, R_y \), then all _qid_ groups containing _r_ must have the same set of sensitive values. This will ensure that the intersection of sensitive values over all such _qid_ groups does not reduce the set of sensitive values compared to each _qid_ group. Thus, the above mentioned critical absence does not occur. Note, (2) does not guarantee the privacy if the life span is “broken,” not continuous. In this case, the two broken lifespan is never checked for privacy guarantee. In other words, the model assumes that a record cannot reappear after its first lifespan; however, this assumption may not be realistic. For example, a patient got some diseases over several releases and recovered, and later on got other diseases again. Consequently, its records will appear in multiple, broken time intervals.

Given a sequence of _m_-invariant \( R_1, \dots, R_{p-1} \), Xiao and Tao [251] maintain a sequence of _m_-invariant \( R_1, \dots, R_p \) by minimally adding counterfeit

### Table 10.9: Raw data \( T_2 \)

| Not release | Quasi-identifier (QID) | | Sensitive |
|---|---|---|---|
| Rec ID | Age | Salary | Surgery |
| 1 | 31 | 22K | Transgender |
| 4 | 33 | 35K | Urology |
| 12 | 25 | 31K | Vascular |
| 7 | 47 | 43K | Transgender |
| 9 | 53 | 36K | Urology |
| 5 | 51 | 30K | Vascular |
| 13 | 56 | 40K | Urology |
| 14 | 64 | 41K | Transgender |
| 11 | 66 | 44K | Urology |
| 15 | 70 | 54K | Urology |
| 16 | 75 | 46K | Vascular |

### Table 10.10: 2-anonymous and 2-diverse \( R_2 \)

| Not release | Quasi-identifier (QID) | | Sensitive |
|---|---|---|---|
| Rec ID | Age | Salary | Surgery |
| 1 | 31-33 | 22K-35K | Transgender |
| 4 | 31-33 | 22K-35K | Urology |
| 12 | 35-53 | 31K-43K | Vascular |
| 7 | 35-53 | 31K-43K | Transgender |
| 9 | 35-53 | 31K-43K | Urology |
| 5 | 51-56 | 30K-40K | Vascular |
| 13 | 51-56 | 30K-40K | Urology |
| 14 | 64-66 | 41K-44K | Transgender |
| 11 | 64-66 | 41K-44K | Urology |
| 15 | 70-75 | 46K-54K | Urology |
| 16 | 70-75 | 46K-54K | Vascular |

data records and generalizing the current release \( R_p \). The following example illustrates the general idea of counterfeited generalization.

### Example 10.12

Let us revisit Example 10.11, where the hospital has published \( R_1 \) (Table 10.8) and wants to anonymize \( T_2 \) for the second release \( R_2 \). Following the method of counterfeited generalization [251], \( R_2 \) contains two tables:

- 1. The generalized data table (Table 10.11) with two counterfeits \( c_1 \) and \( c_2 \). An adversary cannot tell whether a record is counterfeit or real.
- 2. The auxiliary table (Table 10.12), indicating the \( qid \) group \(\{[31-32], [22K-24K]\}\) contains 1 counterfeit, and the \( qid \) group \(\{[47-53], [36K-43K]\}\) contains 1 counterfeit. The objective of providing such additional information is to improve the effectiveness of data analysis.

### Table 10.11: R2 by counterfeited generalization

| Rec ID | Age | Salary | Surgery |
|---|---|---|---|
| c1 | [31-32] | 22K-24K | Transgender |
| c1 | [31-32] | 22K-24K | Plastic |
| 4 | [33-35] | 31K-35K | Urology |
| 12 | [33-35] | 31K-35K | Vascular |
| 7 | [47-53] | 36K-43K | Transgender |
| c2 | [47-53] | 36K-43K | Vascular |
| 9 | [47-53] | 36K-43K | Urology |
| 5 | [51-56] | 30K-40K | Vascular |
| 13 | [51-56] | 30K-40K | Urology |
| 14 | [64-66] | 41K-44K | Transgender |
| 11 | [64-66] | 41K-44K | Urology |
| 15 | [70-75] | 46K-54K | Urology |
| 16 | [70-75] | 46K-54K | Vascular |

### Table 10.12: Auxiliary table

| qid group | Number of counterfeits |
|---|---|
| {[31-32], [22K-24K]} | 1 |
| {[47-53], [36K-43K]} | 1 |

Now, suppose the adversary has a target victim, Annie, with background knowledge Age = 31 and Salary = 22K. By observing R1 in Table 10.8 and R2 with counterfeits in Table 10.11, the adversary can use the background knowledge to identify the qid groups < (31-32; [22K-24K] ) in both releases. Since the qid groups in both releases share the same set of sensitive values { Transgender, Plastic }, the adversary can only conclude that Annie's received surgery is either Transgender or Plastic, with 50% of chance on each. Note, the auxiliary information in Table 10.12 does not provide any additional information to the adversary to crack Annie's sensitive value.

From the above example, we notice that the key to privacy-preserving dynamic data re-publication is to ensure certain “invariance” in all qid groups that record is generalized to in different releases [251]. The privacy model m-invariance captures this notion.

## 10.4 HD-Composition

With m-invariance, we assume that the QID attribute values and the sensitive attribute values of each individual does not change over time. However, in
