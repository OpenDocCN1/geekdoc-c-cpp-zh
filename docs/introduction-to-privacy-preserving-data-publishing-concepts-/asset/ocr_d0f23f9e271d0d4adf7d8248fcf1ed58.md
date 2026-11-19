at only one location, so \(\langle a1 \rightarrow b1 \rangle\) is not a valid sequence and timestamps in a path increase monotonically.

The sensitive and QID values are the object-specific data in the form of relational data. Record and attribute linkages via the QID attributes can be avoided by applying existing anonymization methods for relational data [96, 148, 151, 162, 237]. In this chapter, we focus on eliminating record and attribute linkages via trajectory data as illustrated in Example 14.1.

# 14.2.1.2 Privacy Model

Suppose a data holder wants to publish the trajectory data table \(T\) (e.g., Table 14.1) to recipients for data mining. Explicit identifiers, e.g., name, and SSN, are removed. (Note, we keep the ID in our examples for discussion purpose only.)

We assume that the adversary knows at most \(L\) pairs of location and timestamp that \(V\) has previously visited. We use \(q\) to denote such an a priori known sequence of pairs, where \(|q| \le L\). \(T(q)\) denotes a group of records that contains \(q\). A record in \(T\) contains \(q\) if \(q\) is a subsequence of the path in the record. For example in Table 14.1, \(ID\#1, 2, 7, 8\) contains \(q = \langle f6 \rightarrow c7 \rangle\), written as \(T(q) = \{ID\#1, 2, 7, 8\}\). Based on background knowledge \(q\), the adversary could launch record and attribute linkage attacks. To thwart the record and attribute linkages, we require that every sequence with a maximum length \(L\) in the trajectory data table has to be shared by at least a certain number of records, and the ratio of sensitive value(s) in every group cannot be too high. The presented model, \(LKC\)-privacy [91, 170], reflects this intuition.

# DEFINITION 14.1 LKC-privacy

Let \(L\) be the maximum length of the background knowledge. Let \(S\) be a set of sensitive values. A trajectory data table \(T\) satisfies \(LKC\)-privacy if and only if for any sequence \(q\) with \(|q| \le L\),

+   1. \(|T(q)| \ge K\), where \(K > 0\) is an integer anonymity threshold, and

+   2. \(P(s|q) \le C\) for any \(s \in S\), where \(0 < C \le 1\) is a real number confidence threshold.

LKC-privacy has several nice properties that make it suitable for anonymizing high-dimensional sparse trajectory data. First, it only requires subsequences of a path to be shared by at least \(K\) records. This is a major relaxation from traditional \(k\)-anonymity based on a very reasonable assumption that the adversary has limited power. Second, \(LKC\)-privacy generalizes several traditional privacy models, such as \(k\)-anonymity (Chapter 2.1.1), confidence bounding (Chapter 2.2.2), \((a, k)\)-anonymity (Chapter 2.2.5), and \(t\)-diversity (Chapter 2.2.1). Refer to Chapter 6.2 for a discussion on the generalization of these privacy models. Third, it is flexible to adjust the trade-off between data privacy and data utility, and between an adversary's power and data utility.