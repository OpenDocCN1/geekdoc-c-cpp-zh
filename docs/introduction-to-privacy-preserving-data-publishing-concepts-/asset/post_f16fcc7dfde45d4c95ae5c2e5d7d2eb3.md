
## Table 11.1: Raw tables

| SSN | Class | Sex | ... | Job | Salary | ... |
|:---|:---|:---|:---|:---|:---|:---|
| 1-3 | 0Y4N | Male | | Janitor | 30K | |
| 4-7 | 0Y4N | Male | | Mover | 32K | |
| 8-12 | 2Y3N | Male | | Carpenter | 35K | |
| 13-16 | 3Y1N | Female | | Technician | 37K | |
| 17-22 | 4Y2N | Female | | Manager | 42K | |
| 23-25 | 3Y0N | Female | | Manager | 41K | |
| 26-28 | 3Y0N | Male | | Accountant | 44K | |
| 29-31 | 3Y0N | Female | | Accountant | 44K | |
| 32-33 | 2Y0N | Male | | Lawyer | 44K | |
| 34 | 1Y0N | Female | | Lawyer | 44K | |

![](img/d26b616af703f079de5d6ddf63d95c83_216_0.png)

## FIGURE 11.3: Taxonomy trees and QIDs

party. The integrated table must satisfy both the following anonymity and information requirements:

**Anonymity Requirement**: The integrated table has to satisfy _k_-anonymity as discussed in previous chapters: A data table _T_ satisfies _k_-anonymity if every combination of values on QID is shared by at least _k_ records in _T_, where the _quasi-identifier_ (QID) is a set of attributes in _T_ that could potentially identify an individual in _T_, and _k_ is a user-specified threshold. _k_-anonymity can be satisfied by generalizing domain values into higher level concepts. In addition, at any time in the procedure of generalization, no party should learn more detailed information about the other party other than those in the final integrated table. For example, _Lawyer_ is more detailed than _Professional_. In other words, the generalization process must not leak more specific information other than the final integrated data.

**Information Requirement:** The generalized data should be as useful as possible to classification analysis. Generally speaking, the privacy goal requires masking sensitive information that is specific enough to identify individuals, whereas the classification goal requires extracting trends and patterns that are general enough to predict new cases. If generalization is carefully performed, it is possible to mask identifying information while preserving patterns useful for classification.

In addition to the privacy and information requirements, the data mashup application is an online web application. The user dynamically specifies their requirement and the system is expected to be efficient and scalable to handle high volumes of data.

There are two obvious yet incorrect approaches. The first one is “integrate-then-generalize”: first integrate the two tables and then generalize the integrated table using some single table anonymization methods discussed in Chapters 5 and 6, such as K-Optimize [29], Top-Down Specialization (TDS) [95, 96], HDTDS [171], Genetic Algorithm [123], and InfoGain Mondrian [150]. Unfortunately, these approaches do not preserve privacy in the studied scenario because any party holding the integrated table will immediately know all private information of both parties. The second approach is “generalize-then-integrate”: first generalize each table locally and then integrate the generalized tables. This approach does not work for a quasi-identifier that spans multiple tables. In the above example, the k-anonymity on ⟨Sex, Job⟩ cannot be achieved by the k-anonymity on each of Sex and Job separately.

The rest of this Chapter 11.2 is organized as follows. In Chapter 11.2.1, we illustrate a real-life privacy problem in the financial industry and generalize their requirements to formulate the privacy-preserving data mashup problem. The goal is to allow data sharing for classification analysis in the presence of privacy concern. This problem is very different from cryptographic approach [128, 259], which will be discussed in Chapter 11.3, that allows “result sharing” (e.g., the classifier in this case) but completely prohibits data sharing. In some applications, data sharing gives greater flexibility than result sharing because data recipients can perform their required analysis and data exploration, such as, mine patterns in a specific group of records, visualize the transactions containing a specific pattern, try different modeling methods and parameters.

In Chapter 11.2.3, we illustrate a service-oriented architecture for the problem privacy-preserving data mashup. The architecture defines communication paths of all participating parties, and defines the role of the mashup coordinator who is responsible to initialize the protocol execution and present the final integrated data set to the user. The architecture does not require the mashup coordinator to be a trusted entity.

In Chapters 11.2.4-11.2.5, we discuss two algorithms to securely integrate private data from multiple parties for two different adversary models. The first algorithm assumes that parties are semi-honest. In the semi-honest adversarial model, it is assumed that parties do follow protocol but may try to deduce additional information. This is the common security definition adopted in the Secure Multiparty Computation (SMC) literature [128]. The second algorithm further addresses the data integration model with malicious parties. We show that a party may deviate from the protocol for its own benefit. To overcome the malicious problem, we discuss a game-theoretic approach to combine incentive compatible strategies with the anonymization technique.

The studied algorithm, PPMashup, can effectively achieve an anonymity requirement without compromising the useful data for classification, and the methods are scalable to handle large data sets. The algorithm for the semi-honest model produces the same final anonymous table as the integrate-then-generalize approach, and only reveals local data that has satisfied a given k-anonymity requirement. Moreover, the algorithm for the malicious model provides additional security by ensuring fair participation of the data holders.

In Chapter 11.2.4.4, we discuss the possible extensions to thwart attribute linkages by achieving other privacy requirements, such as \(\ell\)-diversity [162], \((\alpha, k)\)-anonymity [246], and confidence bounding [237].

## 11.2.1 Anonymization Problem for Data Mashup

To ease explanation, we assume the privacy requirement to be the anonymity requirement, \(QID_1, ..., QID_p\), discussed in Definition 7.1, which is in effect \(k\)-anonymity with multiple QIDs. Yet, the privacy requirement is not limited to k-anonymity and can be other privacy models in practice.

## Example 11.2

\((QID_1 = \{Sex, Job\}, 4)\) states that every qid on \(QID_1\) in \(T\) must be shared by at least 4 records in \(T\). In Table 11.1, the following qids violate this requirement:

- (Male, Janitor),
- (Male, Accountant),
- (Female, Accountant),
- (Male, Lawyer),
- (Female, Lawyer).

The example in Figure 11.3 specifies the anonymity requirement with two QIDs.

Consider \(n\) data holders {Party 1, ..., Party \(n\)}, where each Party \(y\) owns a private table \(T_y(ID, Attrs_y, Class)\) over the same set of records. \(ID\) and \(Class\) are shared attributes among all parties. \(Attrs_y\) is a set of private attributes. \(Attrs_i \cap Attrs_j = \emptyset\) for any \(1 \le y, z \le n\). These parties agree to release “minimal information” to form an integrated table \(T\) (by matching the ID) for conducting a joint classification analysis. The notion of minimal information is specified by the *joint anonymity requirement* {(QID_1,k_1),...,(QID_p,k_p)} on the integrated table. QID_i is local if it contains only attributes from one party, and global otherwise.

## DEFINITION 11.1 Privacy-preserving data mashup

Given multiple private tables T_1, ..., T_n, a joint anonymity requirement {(QID_1, k_1), ..., (QID_p, k_p)}, and a taxonomy tree for each categorical attribute in \(\cup QID_j\), the problem of privacy-preserving data mashup is to efficiently produce a generalized integrated table T such that

- 1. T satisfies the joint anonymity requirement,
- 2. contains as much information as possible for classification, and
- 3. each party learns nothing about the other party more specific than what is in the final generalized T. We assume that the data holders are semi-honest, meaning that they will follow the protocol but may attempt to derive sensitive information from the received data.

The problem requires achieving anonymity in the final integrated table as well as in any intermediate table. For example, if a record in the final T has values Female and Professional on Sex and Job, and if Party A learns that Professional in this record comes from Lawyer, condition (3) is violated.

## 11.2.1.1 Challenges

In case all QIDs are local, we can generalize each table T_A and T_B independently, and join the generalized tables to produce the integrated data. However, if there are global QIDs, global QIDs are ignored in this approach. Further generalizing the integrated table using global QIDs does not work because the requirement (3) is violated by the intermediate table that contains more specific information than the final table. It may seem that local QIDs can be generalized beforehand. However, if a local QID_i shares some attributes with a global QID_j, the local generalization ignores the chance of getting a better result by generalizing QID_j first, which leads to a sub-optimal solution. A better strategy is generalizing shared attributes in the presence of both QID_i and QID_j. Similarly, the generalization of shared attributes will affect the generalization of other attributes in QID_i, thus affect other local QIDs that share an attribute with QID_i. As a result, all local QIDs reachable by a path of shared attributes from a global QID should be considered in the presence of the global QID.

## 11.2.1.2 General Join

So far, we have assumed that the join between T_A and T_B is through the common key ID. If the join attributes are not keys in T_A or T_B, a preprocessing step is required to convert the problem to that defined in Definition 11.1.
