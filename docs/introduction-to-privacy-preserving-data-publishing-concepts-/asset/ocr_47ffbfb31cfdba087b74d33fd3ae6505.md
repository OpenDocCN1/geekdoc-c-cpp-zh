Table 10.1: Continuous data publishing: 2-diverse T1

| Job | Sex | Disease |
|---|---|---|
| Professional | Female | Cancer |
| Professional | Female | Diabetes |
| Artist | Male | Fever |
| Artist | Male | Cancer |

Table 10.2: Continuous data publishing: 2-diverse T2 after an insertion to T1

| Job | Sex | Disease |
|---|---|---|
| Professional | Female | Cancer |
| Professional | Female | Diabetes |
| Professional | Female | HIV |
| Artist | Male | Fever |
| Artist | Male | Cancer |

**Example 10.1** Let Table 10.1 be the first release *T_1_. Let Table 10.2 be the second release *T_2_ after inserting a new record to *T_1_. Both *T_1_ and *T_2_ satisfy 2-diversity independently. Suppose the adversary knows that a female lawyer, Alice, has a record in *T_2_ but not in *T_1_, based on the timestamp that Alice was admitted to a hospital. From *T_2_, the adversary can infer that Alice must have contracted either *Cancer_, *Diabetes_, or *HIV_. By comparing *T_2_ with *T_1_, the adversary can identify that the first two records in *T_2_ must be old records from *T_1_ and, thus, infer that Alice must have contracted *HIV_.

**Example 10.2** Let Table 10.1 be the first release *T_1_. Let Table 10.3 be the second release *T_2_ after deleting the record 〈*Professional_, *Female_, *Diabetes_〉 from and inserting a new record 〈*Professional_, *Female_, *Fever_〉 to *T_1_. Both *T_1_ and *T_2_ satisfy 2-diversity independently. Suppose the adversary knows that a female engineer, Beth, must be in both *T_1_ and *T_2_. From *T_1_, the adversary can infer that Beth must have contracted either *Cancer_ or *Diabetes_. Since *T_2_ contains no *Diabetes_, the adversary can infer that Beth must have contracted *Cancer_.

Byun et al. [42] are the pioneers who propose an anonymization technique that enables privacy-preserving incremental data publishing after new records have been inserted. Specifically, it guarantees every release to satisfy *ℓ_-diversity, which requires each *qid_ group to contain at least *ℓ_ distinct sensitive values. Since this instantiation of *ℓ_-diversity does not consider the frequencies of sensitive values, an adversary could still confidently infer a sensitive value of