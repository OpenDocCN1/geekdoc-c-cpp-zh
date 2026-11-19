
![](img/d26b616af703f079de5d6ddf63d95c83_30_0.png)

FIGURE 1.1: Data collection and data publishing ([92])

ient, who will then conduct data mining on the published data. In this book, data mining has a broad sense, not necessarily restricted to pattern mining or model building. For example, a hospital collects data from patients and publishes the patient records to an external medical center. In this example, the hospital is the data holder, patients are record owners, and the medical center is the data recipient. The data mining conducted at the medical center could be any analysis task from a simple count of the number of men with diabetes to a sophisticated cluster analysis.

There are two models of data holders [99]. In the untrusted model, the data holder is not trusted and may attempt to identify sensitive information from record owners. Various cryptographic solutions [258], anonymous communications [45, 126], and statistical methods [242] were proposed to collect records anonymously from their owners without revealing the owners' identity. In the trusted model, the data owner is trustworthy and record owners are willing to provide their personal information to the data holder; however, the trust is not transitive to the data recipient. In this book, we assume the trusted model of data holders and consider privacy issues in the data publishing phase. Every data publishing scenario in practice has its own assumptions and requirements on the data holder, the data recipients, and the data publishing purpose. The following are different assumptions and properties that may be adopted in practical data publishing depending on the application:

### The non-expert data holder.

The data holder is not required to have the knowledge to perform data mining on behalf of the data recipient. Any data mining activities have to be performed by the data recipient after receiving the data from the data holder. Sometimes, the data holder does not even know who the recipients are at the time of publication, or has no interest in data mining. For example, the hospitals in California publish patient records on the web [43]. The hospitals do not know who the recipients are and how the recipients will use the data. The hospital publishes patient records because it is required by regulations [43], or because it supports general medical research, not because the hospital needs the result of data mining. Therefore, it is not reasonable to expect the data holder to do more than anonymizing the data for publication in such a scenario.

In other scenarios, the data holder is interested in the data mining result, but lacks the in-house expertise to conduct the analysis and, therefore, outsources the data mining activities to some external data miners. In this case, the data mining task performed by the recipient is known in advance. In the effort to improve the quality of the data mining result, the data holder could release a customized data set that preserves specific types of patterns for such a data mining task. Still, the actual data mining activities are performed by the data recipient, not by the data holder.

### The data recipient could be an adversary.

In PPDP, one assumption is that the data recipient could also be an adversary. For example, the data recipient, say a drug research company, is a trustworthy entity; however, it is difficult to guarantee every staff in the company to be trustworthy as well. This assumption makes the PPDP problems and solutions to be very different from the encryption and cryptographic approaches, in which only authorized and trustworthy recipients are given the private key for accessing the cleartext. A major challenge in PPDP is to simultaneously preserve both the privacy and information utility in the anonymous data.

### Publish data, not data mining results.

PPDP emphasizes publishing data records about individuals (i.e., micro data). This requirement is more stringent than publishing data mining results, such as classifiers, association rules, or statistics about groups of individuals. For example, in the case of the Netflix data release, useful information may be some type of associations of movie ratings. Netflix decided to publish data records instead of publishing such associations because the participants with data records have greater flexibility to perform required analysis and data exploration, such as mining patterns in one partition but not in other partitions, visualizing the transactions containing a specific pattern, trying different modeling methods and parameters, and so forth. The assumption of publishing data, not data mining results, is also closely related to the assumption of a non-expert data holder.

### Truthfulness at the record level.

In some data publishing scenarios, it is important that each published record corresponds to an existing individual in real life. Consider the example of patient records. The pharmaceutical researcher (the data recipient) may need to examine the actual patient records to discover some previously unknown side effects of the tested drug [79]. If a published record does not correspond to an existing patient in real life, it is difficult to deploy data mining results in the real world. Randomized and synthetic data do not meet this requirement. Also, randomized and synthetic data become meaningless to data recipients who may want to manually interpret individual data records.

Encryption is another commonly employed technique for privacy protection. Although an encrypted record corresponds to a real life patient, the encryption hides the semantics required for acting on the represented patient. Encryption aims to prevent an unauthorized party from accessing the data, but enable an authorized party to have full access to the data. In PPDP, it is the authorized party who may also play the role of the adversary with the goal of inferring sensitive information from the data received. Thus, encryption may not be directly applicable to some PPDP problems.

## 1.2 What Is Privacy-Preserving Data Publishing?

In the most basic form of privacy-preserving data publishing (PPDP), the data holder has a table of the form

D(Explicit_Identifier, Quasi_Identifier, Sensitive_Attributes, Non-Sensitive_Attributes),

where Explicit_Identifier is a set of attributes, such as name and social security number (SSN), containing information that explicitly identifies record owners; Quasi_Identifier is a set of attributes that could potentially identify record owners; Sensitive_Attributes consist of sensitive person-specific information such as disease, salary, and disability status; and Non-Sensitive_Attributes contains all attributes that do not fall into the previous three categories [40]. Most works assume that the four sets of attributes are disjoint. Most works assume that each record in the table represents a distinct record owner.

Anonymization [52, 56] refers to the PPDP approach that seeks to hide the identity and/or the sensitive data of record owners, assuming that sensitive data must be retained for data analysis. Clearly, explicit identifiers of record owners must be removed. Even with all explicit identifiers removed, Sweeney [216] shows a real-life privacy threat on William Weld, former governor of the state of Massachusetts. In Sweeney's example, an individual's name in a public voter list was linked with his record in a published medical database through the combination of zip code, date of birth, and sex, as shown in Figure 1.2. Each of these attributes does not uniquely identify a record owner, but their combination, called the quasi-identifier [56], often singles out a unique or a small number of record owners. Research showed

![](img/d26b616af703f079de5d6ddf63d95c83_33_0.png)

FIGURE 1.2: Linking to re-identify record owner ([217] ©2002 World Scientific Publishing)

that 87% of the U.S. population had reported characteristics that made them unique based on only such quasi-identifiers [216].

In the above example, the owner of a record is re-identified by linking his quasi-identifier. To perform such _linking attacks_, the adversary needs two pieces of prior knowledge: the victim's record in the released data and the quasi-identifier of the victim. Such knowledge can be obtained by observations. For example, the adversary noticed that his boss was hospitalized, therefore, knew that his boss's medical record would appear in the released patient database. Also, it is not difficult for an adversary to obtain his boss's zip code, date of birth, and sex, which could serve as the quasi-identifier in linking attacks.

To prevent linking attacks, the data holder publishes an anonymous table

$T(QID', \text{Sensitive\_Attributes}, \text{Non-Sensitive\_Attributes})$,

$QID'$ is an _anonymous_ version of the original $QID$ obtained by applying _anonymization_ operations to the attributes in $QID$ in the original table $D$. Anonymization operations hide some detailed information so that multiple records become indistinguishable with respect to $QID'$. Consequently, if a person is linked to a record through $QID'$, the person is also linked to all other records that have the same value for $QID'$, making the linking ambiguous. Alternatively, anonymization operations could generate a synthetic table $T$ based on the statistical properties of the original table $D$, or add noise to the original table $D$. The _anonymization problem_ is to produce an anonymous $T$ that satisfies a given privacy requirement determined by the chosen privacy model and to retain as much data utility as possible. An _information metric_ is used to measure the utility of an anonymous table. Note, the Non-Sensitive_Attributes are published if they are important to the data mining task.
