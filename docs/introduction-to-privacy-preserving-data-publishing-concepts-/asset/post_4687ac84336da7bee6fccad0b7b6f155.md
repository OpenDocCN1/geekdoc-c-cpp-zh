
## 14.6 Summary

We have studied the problem of anonymizing high-dimensional trajectory data and shown that traditional QID-based anonymization methods, such as k-anonymity and its variants, are not suitable for anonymizing trajectories, due to the curse of high dimensionality. Applying k-anonymity on high-dimensional data would result in a high utility loss. To overcome the problem, we discuss the LKC-privacy model [91, 170], where privacy is ensured by assuming that an adversary has limited background knowledge about the victim. We have also presented an efficient algorithm for achieving LKC-privacy with the goal of preserving maximal frequent sequences, which serves as the basis of many data mining tasks on sequential data.

The Never Walk Alone (NWA) [1] algorithm studied in Chapter 14.3 employs clustering and space translation to achieve the anonymity. The drawback of the clustering phase in NWA is that it may have to restart a number of times in order to find a suitable solution. Another drawback is that the space translation produces untruthful data. In contrast, the LKC-privacy approach presented in Chapter 14.2 does not require continuous data and employs suppression for anonymity. Thus, the LKC-privacy approach preserves the data truthfulness and maximal frequent sequences with true support counts. Preserving data truthfulness is important if the data will be examined by human users for the purposes of auditing and data interpretation. Moreover, NWA does not address the privacy threats caused by attribute linkages. Yarovoy et al. [263] consider time as a QID attribute. However, there is no fixed set of time for all moving objects, or rather each trajectory has its own set of times as its QID. It is unclear how the data holder can determine the QID attributes for each trajectory.

## 15.1 Introduction

In 2001, Enron Corporation filed for bankruptcy. With the related legal investigation in the accounting fraud and corruption, the Federal Energy Regulatory Commission has made public a large set of email messages concerning the corporation. This data set is known as the _Enron corpus_, and contains over 600,000 messages that belong to 158 users, mostly senior management of Enron. After removing duplicates, there are about 200,000 messages. This data set is valuable for researchers interested in how emails are used in an organization and better understanding of organization structure. If we represent each email user as a node, and create an edge between two nodes when there exists sufficient email correspondence between the two corresponding individuals, then we arrive at a data graph, or a social network.

It is natural that when such data are made public, the involved individuals will be concerned about the disclosure of their personal information, which should be kept private. This data set is quoted in [11] as a motivating example for the study of privacy in social networks. Such a set of data can be visualized as a graph as shown in Figure 15.1.

It is observed that social networks are abundant on the Internet, corporate correspondences, networks of collaborating authors, etc. Social networking websites such as Friendster, MySpace, Facebook, Cyworld, and others have become very popular in recent years. The information in social networks becomes an important data source, and sometimes it is necessary or beneficial to release such data to the public. Other than the above utilities of the Enron email data set, there can be other kinds of utility for social network data. Kumar et al. [147] study the structure and evolution of the network. Getoor and Diehl [100] prepare a survey on link mining for data sets that resemble social networks. McCallum et al. [167] consider topic and role discovery in social networks.

To this date, not many data sets have been made public because of the associated privacy issues. It is obvious that no employee of Enron would like his/her identity in the data set to be disclosed since it means that their messages to others, which were written only for the recipient(s), would be disclosed. Anonymous web browsing is an example where people want to conceal any behavior that is deemed unethical or disapproved by society. It becomes important to ensure that any published data about the social networks would not violate individual privacy. In this chapter we examine the related issues and explore some of the existing mechanisms.

### 15.1.1 Data Models

Different models have been proposed with respect to social network data that are published or made available to the public. The following are some of such models

- A simple model: The data set is given by a graph G = (V, E), where V is a set of nodes, and E is a set of edges. Each node is an entity of interest. In social networks, each node typically corresponds to an individual or a group of individuals. An edge represents a relationship between two individuals.
- Labeled nodes: In [271], the graph G = (V, E) is enriched with labels, let L be a set of labels, there is a mapping function L : V -> L which assigns to each node in V a label from L. For example, the occupation of an individual can be used as a label. Figure 15.2 shows a social network with labeled nodes, where A, B, C are the labels.
- Nodes with attached attributes or data: Each node typically is an individual, so each node is associated with some personal information. In the Enron data set, the emails sent or received by an individual can be seen as attached data to the corresponding node.
- Sensitive edges: The data set is a multi-graph G = (V, E1, E2, ..., Es), where V is a set of nodes, and E1 are sets of edges. Es correspond to the sensitive relationships. There can be different sets of edges where each set belongs to a particular class. Edges can also be labeled with more information about the relationships.

### 15.1.2 Attack Models

The anonymization problem of social networks depends on the background knowledge of the adversary and the model of privacy attack, which can be the identification of individuals in the network or the relationship among individuals.

Li et al. [153] suggest that there are two types of privacy attacks on social networks:

- identity disclosure: With a social network, this is to link the nodes in the anonymized network to real world individuals or entities. Conceptually, the system may choose a value of k, and make sure that in the released

![](img/d26b616af703f079de5d6ddf63d95c83_308_0.png)

FIGURE 15.1: A social network

social network \( G' \), which can be different from the original data \( G \), no node \( v \) in \( G' \) can be re-identified with a probability of greater than \( 1/k \), based on the assumption of the adversary's background knowledge. Most existing mechanisms would try to ensure that at least \( k \) different nodes are similar in terms of the adversary's knowledge about the target of attack, so that each of the \( k \) nodes has the same chance of being the culprit.
- attribute disclosure: With a social network, each node represents an individual or a group of individuals. There can be attributes attached to each node, such as personal or group information. Sometimes, such information can be considered sensitive or private to some individuals.

With graph data, another type of attack is identified:

- link re-identification: Links or edges in a social network can represent sensitive relationships. In cases where the identity of nodes are released to some user groups, some individuals may not want their relationship to some other individuals to be discovered.

#### 15.1.2.1 Passive Attacks

The terms passive versus active attacks are used to differentiate between cases where the adversary only observes the data and does not tamper with the data versus the cases where the adversary may change the data for attack purposes.

#### Basis of Attacks: Background Knowledge of Adversary

In a social network, an individual may be identified based on the attribute values and also the relationships with other individuals [235]. Before we introduce the kinds of adversary's knowledge, we need some definitions.

**DEFINITION 15.1 Induced subgraph** Given a graph $G = (V, E)$, with node set $V$ and edge set $E$, let $S$ be a set of nodes in $V$, the induced subgraph of $G$ on $S$ is $G(S) = (S, E')$, where $E' = \{(u, v)|(u, v) \in E, u \in S, v \in S\}$.

**DEFINITION 15.2 1-neighborhood** Given a graph, $G = (V, E)$, if $(u, v) \in E$, then $u$ and $v$ are neighbors to each other. Suppose $u \in V$, let $W$ be the set of neighbors of $u$. The 1-neighborhood of $u \in V$ is the induced subgraph of $G$ on $\{u\} \cup W$.

#### $\mathcal{H}_t$: Neighborhood Knowledge

Hay et al. [111, 110] consider a class of queries, of increasing power, which report on the local structure of the graph a target node. For example, Hay et al. [111, 110] define that

- $\mathcal{H}_0(x)$ returns the label of a node $x$ (in case of unlabeled social network, the nodes are not labeled, $\mathcal{H}_0(x) = \epsilon$),
- $\mathcal{H}_1(x)$ returns the degree of node $x$, and
- $\mathcal{H}_2(x)$ returns the multiset of the degrees of each neighbor of $x$.

For example, consider the node $x_1$ in Figure 15.2.

```
$\mathcal{H}_0(x_1) = A$
$\mathcal{H}_1(x_1) = 2$
$\mathcal{H}_2(x_1) = \{2, 4\}$
```

The queries can be defined iteratively, where $\mathcal{H}_t(x)$ could return the multiset of values which are the result of evaluating $\mathcal{H}_{t-1}(x)$ on the set of nodes adjacent to $x$. For example,

- $\mathcal{H}_t(x) = \{\mathcal{H}_{t-1}(z_1), \mathcal{H}_{t-1}(z_2), \dots, \mathcal{H}_{t-1}(z_m)\}$,

where $z_1, \dots, z_m$ are the neighbors of $x$.

#### Subgraph Knowledge

Hay et al. [110] suggest that other than $\mathcal{H}_t$, a stronger and more realistic class of query is subgraph query, which asserts the existence of a subgraph
