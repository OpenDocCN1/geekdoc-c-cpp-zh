
The TV of the ith cloud consumer may be evaluated as

TVcc = e^t * (U_i * (PNS) + PC) (10.2)

where
n is the number of cloud consumers who have been serviced
m is the tolerance threshold
U_i is the user experience of the ith customer
VMI is the number of virtual machines launched for a job
VMr is the number of virtual machines required for a job

Penalty (PN) is the punishment given due to malicious behavior, and prize (PS) is the total number of awards given to the CSP by the CB for trustworthy behavior. Prize points (PPi) are the awards for trustworthiness given to the ith customer by the CB, and PNS is the PN or PS awarded to the CSP by the CB. PC is the award given to ith customer and by the CB. If positive trust value shows up, it is multiplied with e^t to reduce the trust value with time. If negative trust value shows up, it is multiplied with e^t to further reduce the trust value with time.

Figure 10.7 shows the message packets of the cloud consumers.

Here, Message ID is the unique message identifier. The source cloud consumer ID is the identity of the message sender. The destination cloud consumer ID is the identity of the customer who receives the message. B stands for broadcasting. S/G field specifies whether the message is a service request or a gossip message. The user experience field can have the values +1 or -1 according to user satisfaction. The time stamp field is given to avoid message replay attacks. Figure 10.8 shows the architecture of a mobile agent-based trustworthy infrastructure.

![](img/d3b5170e189cada47beca3ef7379bd74_282_0.png)

FIGURE 10.7 Message packets of cloud consumers.

![](img/d3b5170e189cada47beca3ef7379bd74_283_0.png)

FIGURE 10.8 Architecture of Mobile agent-based trustworthy infrastructure.

## 10.8.4 Building Trustworthy Social Network Based on Call Behavior

Since interest in smartphones has increased tremendously, people are aware of the newly developed applications for them. Social networking applications are in the frontline of these applications. We may define the concept of friend in a social networking context in a new way. By analyzing the calling pattern of the smartphone user, we may calculate the trust value of different persons. The trust value is dependent on frequency, intimacy, and recency. Based on that trust value, a local social network can be made where only the people directly connected through call are involved. Next, based on the different local social networks of different users, a global social network can be made. In the global social network, all the local social networks are connected. This aspect of MCC is given in detail by Kim and Park [16] and Chen et al. [17].

For implementation, we may extract the call details of a smartphone user. Then, we may create a local social network of each user by calculating the trust value based on the call behavior pattern. Also, the rank of each associated user is made based on the trust value. Next, we need to send each user’s data to the cloud server for the creation of a global social network. A global rank is made there to facilitate the creation of the global social network. This particular kind of application may be interesting and effective for social network providers as well as mobile users. Figure 10.9 shows the dependencies of call behavior trust.

Table 10.1 describes the different parameters used to determine the trust values of different users in the existing model.

Call frequency is related to the total number of calls between two smartphone users.

![](img/d3b5170e189cada47beca3ef7379bd74_284_0.png)

FIGURE 10.9 Call behavior trust dependencies.

TABLE 10.1 Parameters Used in Trust Calculation

| Parameters | Description |
| :--- | :--- |
| Talk<sub>X,Y</sub> | It calculates the total number of calls between X and Y. |
| D<sub>X,Y</sub> | It means the total time of each call made by X to Y. |
| Recency<sub>X,Y</sub> | It means how current the call between X and Y was. Trust decreases with time. So, a recent call is more important than a past call. |

Formally, call frequency can be defined as follows:

```
Frequency_{X,Y} = \frac{Talk_{X,Y}}{\sum_{P=1}^{n} Talk_{X,P}} (10.3)
```

Intimacy is related to the duration of calls among users. Call duration is again divided into two parts: call send duration and call receive duration.

Call send duration is defined as follows [16]:

```
Duration S_{X,Y} = \frac{\sum D_{X,Y}}{\sum_{P=1}^{n} D_{X,P} + \sum_{P=1}^{n} D_{P,X}} (10.4)
```

Call receive duration is defined as follows [16]:

```
Duration R_{X,Y} = \frac{\sum D_{Y,X}}{\sum_{P=1}^{n} D_{X,P} + \sum_{P=1}^{n} D_{P,X}} (10.5)
```

Finally, intimacy, which is based on duration, is defined as follows:

```
Intimacy_{X,Y} = \theta * Duration S_{X,Y} + (1-\theta) * Duration R_{X,Y} (10.6)
```

where \theta is the weight factor and 0 \le \theta \le 1.

The trust value ($T_{X,Y}$) of user X to Y is calculated as follows:

$T_{X,Y} = \alpha * Frequency_{X,Y} + \beta * Intimacy_{X,Y} + \delta * Recency_{X,Y}$
($\alpha + \beta + \delta = 1, 0 \le \alpha, \beta, \delta \le 1$)

where $\alpha, \beta$ and $\delta$ are three weight factors for the evaluation of the trust value.

Another term that may be relevant in the context of building social networks is “tendency.” Tendency may be formally defined as follows:

$Tendency_A = \frac{\sum_{P=1}^{n} D_{A,P}}{\sum_{P=1}^{n} D_{A,P} + \sum_{P=1}^{n} D_{P,A}}$

where
$0 \le Tendency \le 1$

$\sum_{P=1}^{n} D_{A,P}$ is the total time that user A called to all other n number of users

Analyzing all these phone call data, we may get interesting results, which may help us to develop interesting social networking applications.

## 10.8.5 Trust-Based Mobile Commerce

Mobile commerce (m-commerce) can be regarded as a subset of e-commerce. With the rapid development of wireless technology, we can now conduct business or make purchases from our home. Mobile technology adds mobility to e-commerce. It is now possible to do online business everywhere and anytime with the help of smartphones or notebooks. This aspect of trustworthy mobile commerce is discussed in detail by Liu [18].

But there is a big problem with mobile commerce: the issue of trust. How two strangers can trust each other and proceed for online transactions to conduct business is a big issue to resolve.

### 10.8.5.1 Automated Trust Negotiation

Automated trust negotiation (ATN) is a way to solve the trust problem between two strangers. In this process, digital certificates and credentials are exchanged between two strangers for each other’s identification. The certificates contain attributes for negotiation. A series of digitally signed policies and certificates are disclosed iteratively to establish trust between the two parties [19].

If we integrate ATN into mobile commerce, the problem of trust is solved, but a new problem arises. Mobile devices have power constraints, and they are also not computationally efficient. The ATN process will result in high computation and communication overhead on mobile device.

One solution can be to use cloud computing. The digital certificates and credentials may be kept in cloud server. Whenever the mobile user instructs, the cloud server will do the ATN process on behalf of the mobile user.

Here, again comes the trust problem. All digital certificates, asymmetric keys are kept in the cloud server. What is the guarantee that someone sitting in the server will not misuse them?

### 10.8.5.2 Proxy Certificate

Proxy certificate is a good solution to the aforementioned problem. Instead of keeping long-term credentials, users can generate short-lived proxy certificates and store them in the cloud servers. The temporary certificates have a very short lifetime, typically 6 h. They follow RFC3820 and can be used efficiently in the ATN process. Moreover, if the user wants, any restriction also can be placed on how these certificates can be used. The X.509 extension assures that the digital credentials can be used only if the user provides any request to the cloud server.

### 10.8.5.3 CBTN Protocol for Trust-Based Mobile Commerce

The Cloud-Based Trust Negotiation (CBTN) protocol for mobile commerce works with the aforementioned approach. Through cloud-based, short-lived proxy certificates and using ATN, CBTN protocol establishes a trustworthy relationship between two strangers willing to do online business with mobile devices. At the end of the service, a sequence of operations is sent to users through which they can check if the off-loaded trust negotiation was performed correctly or not.

## 10.9 Conclusion

The evaluation of cloud service provider's trustworthiness is important with respect to cloud users. It helps customers to choose between a number of CSPs and also to access cloud services without any question of data security hazard in their mind. With respect to CSPs also, evaluation of the trustworthiness of the user behavior is essential. It helps the CSPs to encourage actual users and remove malicious users from the system. This is important for the integrity and reliable service delivery of the system.

## Questions

- 1. What do you mean by “trust”? What are the properties of trust?
- 2. Explain the components of trust with respect to MCC.
- 3. How is trust established between two entities? What are the types of trust?
- 4. Explain the relationship of QoS with trust and reputation.
- 5. Describe the evaluation approaches of trust in MCC.
- 6. What is proxy certificate?
