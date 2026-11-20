
processes and provides efficient execution of both short-running and long-running processes.

The business processes that are implemented in an enterprise typically require a mixture of human and IT resources. The types of business processes can vary greatly, ranging from Web services navigation to business transaction support. Business processes can be automatic, recoverable processes or processes that require human interaction. With Business Process Container, you can combine business process technology with any other service offered by the open J2EE architecture.

## J2SE

Some of the J2EE purists will probably question why J2SE can be a possible implementation option, or indeed, why should it even be considered?

Consider for a moment a deployment environment where applications and business processes execute at a remote branch or retail site to cater for offline scenarios. Typically, in these kinds of deployment architectures, you find that the presentation, application, process, and component layers are deployed to every site. (See Table 2-1 on page 14 for architecture layer descriptions.)

Depending on the number of remote sites (and of course the IT budget of your organization), you sometimes find that these type of deployment scenarios do not have a fully compliant J2EE application server processing their applications at every remote site. Sometimes, you find a lightweight application server with only a Web container to process Java Servlets or JSP, or you find only J2SE running in remote sites.

Maintaining and supporting hundreds of application server installations across a country, or even across the globe, can be very costly and difficult to maintain. Some remote sites in rural areas might have to support only one to two users, and if offline processing is important for your business, deploying full J2EE-compliant application servers to all of these sites might be very expensive, again, depending on your organization's IT budget.

Plain Old Java Objects (POJOs) can be used to implement this architecture. You do not have to use a J2C connector in a managed environment, nor do you have to use an application server's pooling services, and so on. Of course, you would probably have to develop most of the quality of services (QOS) that an application server provides to your applications yourself. You would have to develop services such as connection pooling, transaction management, security, multi-threaded access, object pooling, and so on by yourself, as well as a component and execution architecture for your application(s) executing in remote sites.

While we do recommend that you implement this architecture on J2SE, we do acknowledge that some deployment architectures that have to cater for offline processing (also sometimes referred to as disconnected processing) might not have full J2EE compliant application servers deployed to all of remote sites.

> Note: Edward M. Tuggle, in his article Migrating to a service-oriented architecture, Part 2, discusses the Enterprise Workflow Architecture (EWA) framework. EWA is a component and execution architecture that can be used in a J2SE runtime environment. You can view this article at: http://www-106.ibm.com/developerworks/library/ws-migratesoa2/

### 2.4 Architecture validation

A bad architecture can have the following characteristics:

- Monolithic, so even small changes are distributed through code and cause unpredictable results with long compile, link, and debug cycle times
- Hidden implicit coupling in code
- Multiple and inconsistent ways of doing the same thing
- Not documented and so has a high learning curve

What is the criteria that you should use to validate an architecture? Table 2-10 lists some suggestions by Dana Bredemeyer (see http://www.bredemeyer.com).

| Architecture validation | Description |
|---|---|
| Good | Technically sound and clearly represented. A good architecture solves the problem that it solves well, but it does not necessarily solve the right problem. |
| Right | Meets the needs and objectives of stakeholders and the System. A right architecture is one that enables the development organization to implement the current business strategy and to evolve to keep pace with changes in business strategy. |
| Successful | The architecture was actually used in designing and developing the system. |

## Scenario overview and design

This chapter discusses the scenario that we chose to better explain and illustrate how to implement a service oriented architecture (SOA) using J2EE. It gives a description of the scenario and explains the business and technology requirements for the scenario. This chapter also illustrates the technical design and system architecture and explains the interaction between systems and their services.

### 3.1 Scenario description and requirements

This scenario involves the ITSO Trading Firm, which provide customers with the service to buy and sell stocks.

A customer at an internet trading site creates a request to buy a number of shares at a target price. The system processes the order by validating the order. Then, the system retrieves the current stock analysis information and performs a risk analysis using the customer's profile. The system debits the user's account for the amount required, then places a request with the brokerage system for the number of shares desired. If successful, the customer is sent an e-mail notification. If the purchase request fails, the customer's account is then credited, and a notification of the failure is sent via e-mail.

#### 3.1.1 Business description

ITSO Trading Firm allows customers to login to the trading Web site and perform queries on company stocks and purchases and to sell shares of stocks.

A customer can place an order with the system, which retrieves a quote to withdraw money to purchase the stock, then place an order with the broker. Figure 3-1 shows the business view for this scenario.

![](img/5b2c9dea5bc3d31d7583d88aca94b088_81_0.png)

Figure 3-1 ITSO Trading Firm business

The Internet Trading System from ITSO Trading Firm provides customers the option to link to their checking account to provide funds for the stocks they buy and sell. The firm uses the stock quote service from ITSO FastQuote Incorporated which updates the firm's quote data store periodically. The information that is updated includes stock price and analysis information. The firm also uses the ITSO Trading Firm Stock Brokerage System to acquire the shares of stocks for their customers. The firm allows customers to place conditions on orders when buying and selling shares. These conditions include:

- The ability to place a future order based on a target stock price.
- The ability to place a time based restriction on an order.
- The ability to place an order based on company stock analysis.

The firm provides e-mail notification to customers on the outcome of their orders.

The firm uses stock and customer information to make trading decisions based on business rules and policies. The stock quote service provides analysis information that is used when applying policies on an order. The trading services allows for risk based investments using the customer's risk profile and the stock performance analysis data.

ITSO Trading Firm plans in the near future to replace the periodic data repository system which holds stock information with an SAP system. This system change needs to be considered in the design of the solution.

#### 3.1.2 Business use cases

This use case covers the basic flow to be completed for this scenario. The Buy Shares use case shows the associations between different systems as seen by the business. Figure 3-2 displays the use case for when a customer issues a request to buy shares through the Internet Trading System.

![](img/5b2c9dea5bc3d31d7583d88aca94b088_82_0.png)

Figure 3-2 Customer Buy Shares use case

A trader or customer issues a request with the Internet Trading System to purchase a number of shares of a certain stock. The Internet Trading System validates the stock with the Trader Application. Then, it proceeds to retrieve stock analysis and match it against the customer's profile. An order to buy the stock is then issued with the brokerage system. Not shown in this use case is the notification for a successful order request via e-mail. The place buy order request is a composite use case which involves several other use cases which are described later in this chapter, showing how the trading and brokerage system are used.

Figure 3-3 illustrates the use case for the place order activity within the buy shares scenario.

![](img/5b2c9dea5bc3d31d7583d88aca94b088_83_0.png)

Figure 3-3 Place Order use case

The trading system debits the customer's account and submits an order request the brokerage system. The send order request is a composite use case which involves the asynchronous request for the order to the brokerage system.

Figure 3-4 shows the retrieve stock use case.

![](img/5b2c9dea5bc3d31d7583d88aca94b088_83_1.png)

Figure 3-4 Retrieve Stock Analysis use case
