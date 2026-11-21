# 10.8 Detailed Study of Various Aspects of Trust in MCC

Various aspects of trust in MCC are essential for CSPs, cloud consumers, and other related entities. The trustworthy frameworks in MCC are very important as they form the essential basis for the secure and trustworthy operation of MCC. Both CSPs and cloud consumers are benefitted through these frameworks. A brief study has been conducted on these and is discussed in this section.

# 10.8.1 User Behavior Trust

Cloud providers offer their services to cloud users. Users may be authentic or malicious. Authentic users are interested in doing their job with the service provided by the CSPs. Malicious users, who might be competitors, always try to harm the CSPs. They might run an application that may take maximum resources. Malicious codes may interfere with other genuine users. So, CSPs must evaluate the trustworthiness of users by analyzing user behavior. Traditional user identification and authentication are not enough. User behavior trust evaluation allows CSPs to provide services more reliably to genuine users. CSPs should eliminate malicious users from their domain by evaluating user behavior trust for the sake of their own performance. The details of user behavior trust have been provided by Li-qin et al. [13].

# 10.8.1.1 Evaluation Principles of User Behavior Trust

Some evaluation principles of user behavior trust are as follows:

+   - Trust value attenuates over time. Old or out-of-date user behavior record or trust value has the natural decreasing property in evaluation.
+   - Recent behavior plays an important role in trust evaluation. While abnormal behavior has a great influence in trust evaluation, conventional behaviors are less significant.
+   - The user behavior trust evaluation is based on a large number of historical behaviors of user.
+   - The trust value should increase slowly. It is very risky if we assign a high trust value to a user who has accessed the cloud only a few times.
+   - At the time of finding cheating behavior, reduced trust value has greater importance than that gradually increased. It can prompt the user to reduce fraud.

# 10.8.1.2 Decomposition of User Behavior Trust

User behavior trust can be subdivided into four categories:

+   1. Contract behavior sub-trust: Contract behavior sub-trust tells us whether the user behavior complies with the legal agreement between CSPs and cloud consumers. Setting up a proxy server or excessive downloads may not be according to SLAs.
+   2. Security behavior sub-trust: Security behavior sub-trust implies whether the user has the tendency to attack the CSP infrastructure. An attack on cloud resources or hacking other user's information belongs to this category.