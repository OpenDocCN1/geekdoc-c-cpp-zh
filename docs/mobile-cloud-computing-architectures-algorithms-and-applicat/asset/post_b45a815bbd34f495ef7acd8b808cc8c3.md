
## 10 Trust in Mobile Cloud Computing

![](img/d3b5170e189cada47beca3ef7379bd74_269_0.png)

ABSTRACT Trust of an object refers to the goodness, honesty, reliability, and faithfulness of it. Trust a system that works according to our expectation. In mobile cloud computing, trust is a vital parameter because in this case personal data storage and data processing occur remotely within the long-distance cloud. In this chapter, we have discussed different types of trust in mobile cloud computing. We have also discussed how the trust of the entire system can be increased with the removal of malicious users.

KEY WORDS: cloud, mobile cloud computing, trust, QoS.

### 10.1 Introduction

Cloud computing is an emerging computing paradigm. It offers substantial cost saving in the IT budget. According to the National Institute of Standards and Technology [1], cloud computing is a model for enabling convenient, on-demand network access to a shared pool of configurable computing resources (e.g., networks, servers, storage, applications, and services) that can be rapidly provisioned and released with minimal management effort or service provider interaction.

Cloud computing has some good features such as low investment, easy maintenance, flexibility, fast deployment, reliable service, availability, scalability, pay-per-use model, elasticity, broad network platforms, and multi-tenancy. There are three kinds of cloud service models: software as a service (SaaS), platform as a service (PaaS), and infrastructure as a service (IaaS).

Mobile cloud computing (MCC) is the integration of cloud computing with mobile devices and mobile networks. So, MCC offers mobility over cloud computing. It uses the cloud computing technology through mobile devices. Basically, MCC refers to an infrastructure where both data storage and data processing operations happen outside the mobile device and in the cloud servers. Although cloud computing as well as MCC seems very attractive, it is still not welcome in most places. One of the main reasons behind this is the issue of trust. Trust is a challenge in cloud computing, MCC, sensor network, MANET, and e-commerce-related areas.

According to dictionaries, trust means firm belief in the reliability, goodness, honesty, effectiveness, faithfulness, or ability of someone or something. Trust provides confidence and reliance in something that is expected to behave or deliver as promised. We trust a system that we know thoroughly and that behaves according to our expectation. We trust a system less if it gives us insufficient information about its services and with which it is not secure to work.

The issue of trust is one of the biggest obstacles for the development of cloud computing. In 2010, Fujitsu Research Institute found in a survey that 88% of potential cloud consumers were worried about the security of their data [2]. Cloud consumers are always worried about who has access to their data in the cloud servers. They demand more awareness of what goes on in the backend physical server. Such surveys demonstrate the urgency for practitioners and researchers to quickly remove the obstacles to trust. Trustworthiness between cloud service providers (CSPs) and cloud consumers is very important for the wide acceptability of MCC. CSPs must evaluate and encourage trustworthy customers as well as remove malicious customers from the system. This will lead them to provide reliable and effective services. Cloud consumers should also follow trustworthy CSPs and avoid unethical CSPs. To gain consumer trust, CSPs must offer better transparency, more consumer control of data and processes, and clearly stated security provisions. A trustworthy relationship is a must between the CSPs and the cloud consumers for the effective worldwide deployment of MCC. If mobile users do not trust the CSPs and keep themselves away from availing cloud computing services, the entire MCC technology will become useless.

### 10.2 Trust Properties

Some important properties of trust are as follows [3, 4]:

- Trust is field specific. It has different attributes in different application areas. So, the meaning of trust should be confined within a few specific fields.
- In mathematical sense, trust is not symmetric. If entity X trusts entity Y, it does not mean that entity Y will also trust entity X.
- Trust is not transitive. This means, if entity X trusts entity Y and entity Y trusts entity Z, it does not guarantee that entity X trusts entity Z.
- Trust may change dynamically. For example, a cloud consumer’s degree of trust on a specific CSP is dynamically adjusted with the change in the CSP’s performance and quality of service.
- Trust is a probabilistic value about an entity, and it is generally within the range of real numbers between 0 and 1. In initial condition, trust value is 0.5.
- Trust is multidimensional. An example may be when we calculate the trust value of a transaction entity in e-commerce. Here, the trust value may be evaluated using the trust attributes such as product quality, product price, product delivery speed, etc.
- Trust is personal belief in some entity. Different people may come from different backgrounds, and they may have different criteria to judge a single entity. So, the confidence level may vary from person to person on the same system or entity.

### 10.3 Components of Trust

We may classify the components of trust in the following categories, as shown in Figure 10.1 [2].

### 10.3.1 Security

Security makes it difficult or uneconomical for an unauthorized person or hacker to access confidential information or resources. An example is encryption technique.

### 10.3.2 Privacy

Privacy is every individual’s fundamental right. Privacy techniques protect against leakage or exposure of personal data.

![](img/d3b5170e189cada47beca3ef7379bd74_272_0.png)

FIGURE 10.1 Components of trust.

### 10.3.3 Auditability

Auditability is the ability to evaluate an organization, system, process, project, or product. Auditing means a systematic examination of operations, statements, data, records, and performances of a system or an enterprise for a specific purpose [5]. In the auditing process, the auditor collects evidence, evaluates it, and makes a judgment, which is communicated through the audit report. Auditing is done by an independent body.

### 10.3.4 Accountability

Accountability guarantees that all operations carried out by individuals, systems, or processes can be uniquely identified and that the trace to the author and the operation is kept [6]. It is also called traceability.

### 10.4 Types of Trust

Broadly, there are three types of trust [7]: direct trust, indirect trust, and hybrid trust.

### 10.4.1 Direct Trust

If an entity trusts another through direct association or direct communication, this type of trust is called direct trust. In Figure 10.2, entities X and Y are in direct interaction.

![](img/d3b5170e189cada47beca3ef7379bd74_273_0.png)

FIGURE 10.2 Direct trust.

### 10.4.2 Indirect Trust

An entity can indirectly trust another based on the recommendations of others. If two entities are not directly associated and know each other through a third entity, this type of trust may occur. Indirect trust is required when two entities have no prior interaction. Hence, the trust value will be calculated based on observation and recommendation. In Figure 10.3, node Z has indirect trust on Y based on the recommendation of the trusted entity X.

### 10.4.3 Hybrid Trust

Hybrid trust is computed based on both direct experience and recommendation information, as shown in Figure 10.4. Here, entity Z directly trusts Y and X. Moreover, X may have recommended Z to trust Y. So, Z may also indirectly trust Y. At the end, we can say that Z has hybrid trust on Y.

![](img/d3b5170e189cada47beca3ef7379bd74_273_1.png)

FIGURE 10.3 Indirect trust based on recommendation.

![](img/d3b5170e189cada47beca3ef7379bd74_273_2.png)

FIGURE 10.4 Hybrid trust from Z to Y.
