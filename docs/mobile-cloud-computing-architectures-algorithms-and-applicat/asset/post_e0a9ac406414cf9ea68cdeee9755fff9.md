
Customers are of two types:

- Low relinquish probability P(L) where 0 < P(L) <= 0.5.
- High relinquish probability P(H) where 0.5 < P(H) <= 1.

When a customer requests for a service for the first time, the value of P(L/H) is set to 0.3, which is the average of 0.1 and 0.5, that is, low relinquish probability is set. Customers may have fluctuating behavior in utilizing resources, which may prove deceptive in making decision for resource allocation. A_i is the constant variable assigned to a user according to the history of average overall relinquish probability defined as

$$
A_i = \begin{cases} \left( \sum_{k=0}^{n} P_i \left( \frac{L}{H} \right)_k \right) P_i \left( \frac{L}{H} \right)_{last} & \text{where } k > 0 \\ = 0.3 & \text{where } k = 0 \end{cases} \quad (12.2) (12.3)
$$

With the help of Equations 12.2 and 12.3, the cloud broker can estimate the requirement of resources. It helps in power consumption management. Resource allocation for different types of users is presented in Figure 12.9.

### 12.2.5.4 Pricing and Billing

The price for service “Sr” requested by a customer having low relinquish probability is given by Jad et al. [8]

$D_{SP(L)} = \int_{0}^{t} (C_{p_t} + \mu_t + A * \beta)$ (12.4)

where \beta is the ratio set by a broker (e.g., 15% of the total resources).

![](img/d3b5170e189cada47beca3ef7379bd74_315_0.png)

FIGURE 12.9 Resource prediction for different types of users. (From Aazam, M. and Huh, E.N., Advanced resource reservation and QoS based refunding in cloud federation, Proceedings of 33rd IEEE GLOBECOM, 2014, pp. 8–12.)

The price for service “Sr” requested by a customer having high relinquish probability is given by

$$
D_{SP(H)} = \int_{0}^{t} (C_{p_t} + \mu_t + A * \beta)
$$

where the low and high relinquish probabilities $\mu_L$ and $\mu_H$ are given by

$$
\mu_L = \frac{(C_p * P_L)}{\delta}
$$

$$
\mu_H = \frac{(C_p * P_H)}{\delta}
$$

where $\delta$ is the total profit earned so far by CSPs from the current customer.

The more the profit earned from a customer, the lesser the value of $\mu$ added to the basic price for that customer; that is, the final price for the requested service will be less. The service price for different types of users is presented in Figure 12.10.

If a customer discontinues an ongoing service, the broker has to stop the service and refund the remaining amount to that customer. To calculate the refundable amount, the broker has to take into account a number of factors such as total service consumed by the customer, resources utilized by the customer, value of the service, and server downtime. Therefore, the refundable amount can be formulated as follows:

$$
Y_i = Y_{im} + Y_{deg} + Y_{dt}
$$

where

- $Y_i$ is the total amount to refund
- $Y_{im}$ is the refund amount for unutilized resources
- $Y_{deg}$ is the refund to be paid for service quality degradation
- $Y_{dt}$ is the refund to be paid for downtime

![](img/d3b5170e189cada47beca3ef7379bd74_316_0.png)

FIGURE 12.10 Service price for different types of users. (From Jrad, F. et al., SLA based service brokering in intercloud environments, CLOSER, 2012, pp. 76–81.)

The relation between the utilized resources ($R_u$) and unutilized resources ($R_{uu}$) is given by

$R_{uu} = 1 - \left( \frac{R_u}{100} \right)$ (12.9)

Therefore, the refund amount for unutilized resources is given by

$Y_{un} = (R_{uu} * C_{pt}) - \left( \frac{\beta}{R_u} \right)$ (12.10)

As it is not always possible to deliver services as per the SLA, a CSP has to refund to the customer. The amount is calculated as follows:

$Y_{dq} = \left[ \left( \frac{Q_{SLA}}{Q_A} \right) * (C_{pt} - (Q_A * C_{pt})) \right] * \left( \frac{R_u}{100} \right)^2$ (12.11)

where

- $Q_{SLA}$ is the quality promised in the SLA
- $Q_A$ is the quality actually acquired

The value of $Q_A$ varies from 0.1 to 0.9 where 0.1 denotes the worst service delivered and 0.9 means the best service delivered. The SLA always promises the best QoS, so the value of $Q_{SLA}$ is always 0.9. Before introducing $Y_{dt}$, some capitalized terms used in the SLA are discussed as follows:

- Affected customer ratio ($C_A$): This is the ratio of unique visitors as measured by IP addresses affected by the unscheduled service outage to the total unique visitors as measured by IP addresses.
- Customer planned downtime: This is the downtime specified by customers, which is to be excluded from any calculation of outage period.
- Unplanned downtime: This is the total downtime minutes resulting from any condition or event beyond the company's reasonable control.
- Availability ($M_A$): This is calculated by adding the customer planned downtime and the unplanned downtime and subtracting the total value from the total number of minutes in the month.
- Outage period ($M_{up}$): This is equal to the number of downtime minutes resulting from an unscheduled service outage.

For this downtime inconvenience, CSPs have to refund the affected customers. The amount is calculated as follows:

$Y_{dt} = C_{pt} * \left[ \frac{(M_{up} * C_A)}{M_A} \right]$ (12.12)

Hence, by adding the parameters $Y_{un}$, $Y_{dq}$ and $Y_{dt}$, the total refundable amount $Y_t$ is determined and presented in Figure 12.11.

![](img/d3b5170e189cada47beca3ef7379bd74_318_0.png)

FIGURE 12.11 Refund amount for different resource consumption.

### 12.2.5.5 System Model and Assumption

A cloud provider offers computer resources such as CPU, memory, storage, and network bandwidth [6]. These resources are used to meet internal user demand.

When the internal demand is less than the capacity, additional resources are offered to the public cloud user after meeting the internal demand. To offer services to internal users, the cloud provider can create a logical pool of computing resources.

Here, the set of cloud provider can be represented by I. Let R_i be the set of resources by the cloud provider i \in I, where R_i = {CPU, Memory, Storage, Network-bandwidth}.

The available resource offered to the public cloud user, that is, the additional offer r \in R_i of the provider i \in I is denoted by R'_i.

In virtual technology, all applications run on virtual machines. The set of applications is denoted by A, where a \in A and a represents an instance of an application. Resource of type r required to support one instance of a virtual machine is denoted by Q_r. Resources of cloud providers are used not only by internal users but also by public cloud users. Cloud providers have to offer services in terms of the number of supplied virtual machines. For an application a, before actually knowing the internal demand, the number of virtual machines required is denoted by x_a. This type of service is called committed offer.

After knowing the actual internal demand, the unutilized resource can be offered to the public cloud users in terms of supplying virtual machines denoted by y_a for application a. This type of service is called additional offer.

Cloud providers have to decide the number of supplied virtual machines in the committed and additional offers. Therefore, the benefit in terms of revenue is maximized.

Without complete information when the decision of a committed offer has to be made, the internal demand (i.e., the number of required virtual machines) of provider i for application a is considered to be random and is denoted by a random variable D_{i,a}.

The internal demand for application a takes value from the set D_{i,a} = {D_{i,a}^1, ..., D_{i,a}^s, ..., D_{i,a}^{|D_{i,a}|}}, where D_{i,a}^s \in D_{i,a} and s denotes the scenario. The probability of demand D_{i,a}^s is denoted by P_r (D_{i,a}^s).

![](img/d3b5170e189cada47beca3ef7379bd74_319_0.png)

FIGURE 12.12 Activity diagram for cloud providers. (From Villegas, D., J. Comput. Syst. Sci, 78, 1330, 2012)

Let \( P_a^{comm} \) be the prices per virtual machine supplied to public cloud users for the committed offer and \( P_a^{add} \) be the prices per virtual machine supplied to public users for the additional offer.

It is assumed that \( P_a^{comm} \ge P_a^{add} \) because the duration of service in the committed offer is longer than that of the additional offer, as shown in Figure 12.12.

Further, it is assumed that once the virtual machine is offered to the public user, it cannot be used by the internal user. Therefore, if an internal demand is not met (i.e., overdemand), the cost of overdemand incurs to the provider per an over-demanded virtual machine.

### 12.2.5.6 Resource and Revenue Sharing among Cloud Providers

Here, a stochastic linear programming game model is discussed to study resource and revenue sharing among cloud providers where the internal demand is random. The game is for a cooperative cloud provider \( i \) in the given coalition \( N \), that is, \( i \) belongs to \( N \), which is a subset of \( I \).

The price maximization is given by [5]

$$
\max_{x_a, y_a, z_a} \sum_{a \in A} (p_a^{comm} x_a) + e_{id} \left( \sum_{a \in A} (p_a^{add} y_a - c_a^{end} z_a) \right) \\
\sum_{a \in A} (x_a + y_a + z_a) Q_a^i \le R^i - \sum_{a \in A} D_{i,a} Q_a^i, \\
\text{Subject to } r \in R_i, \underline{D}_{i,a} \in D_{i,a}, \\
x_a \ge 0, y_a \ge 0, z_a \ge 0
$$

where

- \( x_a \) is the number of virtual machines allotted for internal demand (i.e., committed offer)
- \( y_a \) is the number of virtual machines allotted for public user demand (i.e., additional offer)
- \( z_a \) is the number of virtual machines allotted for overdemand
- \( P_a^{comm} \) is the price per virtual machine supplied to the public cloud user of the committed offer
- \( P_a^{add} \) is the price per virtual machine supplied to the public user for the additional offer
- \( c_a^{end} \) is the price per virtual machine supplied for overdemand
- \( D_{i,a} \) is the expectation over the random variable \( D_{i,a} \) representing the composite internal demand for all applications of provider \( i \)
