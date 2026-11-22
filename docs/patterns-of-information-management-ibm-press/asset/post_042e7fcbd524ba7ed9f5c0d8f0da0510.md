
that their information is of sufficient quality—after all, as they note, “aren’t orders being processed and delivered on time?”

Information quality must be treated like any other business function: It has specific objectives and time frames, a scope, appropriate tasks, and a set of deliverables. MCHS Trading does not have any existing INFORMATION QUALITY PROCESSES beyond the functioning of its basic applications. MCHS Trading is also not yet certain where and how to implement these processes.

The first information quality project runs an INFORMATION PROFILE TRACKING PROCESS against all of its primary customer details repositories to establish a series of quality baselines for each source that can be subsequently utilized for tracking and trend analysis.

This information profiling captures and summarizes the actual data content in terms of its structure and values. The initial INFORMATION VALUES PROFILES produced are used in conjunction with other INFORMATION IDENTIFICATION patterns, such as SUBJECT AREA DEFINITION, SEMANTIC TAGGING, and SEMANTIC MAPPING to build up a picture of the quality of the customer details in each system. (See Figure 2.19.)

![](img/4013b3e9f3f8563c7d49ac3f7af736a1_82_0.png)

Figure 2.19 Information identification applied to all customer sources.

MCHS Trading discovers significant issues related to the E-Shop system. E-Shop is a packaged application and, due to system limitations, certain fields have been reused for different purposes or contain multiple contents. There is limited validation of the information a customer enters. Coupled with cryptic and poorly understood fields, the mapping and subsequent delivery of the information from the E-Shop systems to the Customer Hub is incorrect. MCHS Trading takes the following steps:

- Correct and improve the mapping and delivery of the data from E-Shop to the Customer Hub in the existing INFORMATION FLOW. Improve the INFORMATION DEPLOYMENT PROCESS that transforms the E-Shop information to the format for the Customer Hub with the addition of specific INFORMATION REENGINEERING STEPS, such as STANDARDIZE DATA to replace varied entries with standardized values, VALIDATE DATA to catch unexpected values, CORRECT DATA where certain exceptions can be replaced, ENRICH DATA such as address verification, RESTRUCTURE DATA to align to target formats, and SEPARATE ENTRIES to create multiple records where repeating data occurs. (See Figure 2.20.)

![](img/4013b3e9f3f8563c7d49ac3f7af736a1_83_0.png)

Figure 2.20 Application of information reengineering to standardize and cleanse information from E-Shop.

- Correct and improve the data already in the Customer Hub and the Reporting Hub. This could be a one-time process to clean up the existing values, followed by the deployment of an EVER-GREENING PROCESS operating on the Customer Hub to maintain the values going forward. The ever-greening process utilizes and reuses the same steps as in the information deployment process from the E-Shop to ensure ongoing consistency and quality. (See Figure 2.21.)

![](img/4013b3e9f3f8563c7d49ac3f7af736a1_84_0.png)

Figure 2.21 Application of ever-greening and information reengineering to improve downstream nodes.

- Implement an INFORMATION PROFILE TRACKING PROCESS to continuously collect and utilize the INFORMATION VALUES PROFILES.

- Add an INFORMATION MONITORING PROCESS to ensure that the E-Shop system does not start generating and delivering new issues. This process may form an ancillary information supply chain of quality data that also flows to the Reporting Hub, adding another dimension of insight there.

Resource constraints typically limit the ability to deliver all information quality projects simultaneously, so MCHS Trading must prioritize the initiatives. As organizations such as MCHS Trading increase their maturity in information governance and information quality, such processes are incorporated into other implementation projects and become embedded into key parts of the information supply chains.

## Connecting MCHS Trading into a B2B Trading Partnership

We've looked at the introduction of a Product Hub to serve as the single master copy of the product catalog. This application now controls the flow of product details to the order-processing applications as well as the Shipping and Invoicing applications.

MCHS Trading does not exist in a vacuum. The product catalog with associated product details is based on information provided by suppliers. These are the products that MCHS Trading acquires and then sells to customers. MCHS Trading interacts with these suppliers by reviewing their catalogs, ordering from those catalogs, and paying for the products ordered in the same manner that customers interact with MCHS Trading. (See Figure 2.22.)

![](img/4013b3e9f3f8563c7d49ac3f7af736a1_85_0.png)

Figure 2.22 Interacting with suppliers.

The numbers on the diagram in Figure 2.22 refer to these notes:

- 1. The buyer receives supplier catalogs from suppliers and identifies products to add to the product catalog.
- 2. The buyer updates the Product Hub application with new product details—these are distributed to the order-processing systems, including Shipping.
- 3. When Shipping detects low stock, it sends supplier orders to the Purchasing application, which generates purchase orders, and updates the Accounts Payable application.
- 4. Mail purchase orders to the suppliers.
- 5. Receive invoices from suppliers and match the invoices to the purchase orders in the Accounts Payable application.
- 6. Issue payments to the suppliers for products ordered.
- 7. The suppliers ship the ordered stock.
- 8. The warehouse receives stock and the associated bills of lading from the suppliers.
- 9. Send stock inventory updates into the Shipping application, including updates to the Re-Stocking information store used by Customer-Care.

The interaction between the buyers and supplier is currently manual. Some interactions are INFORMATION FLOWS, but these are point-to-point, separate from all other processing and are surrounded by considerable manual effort involving paper-based input and output. MCHS Trading and its suppliers want to speed this up in two ways. When the suppliers update their product details, they want to send them to MCHS Trading electronically. When MCHS Trading needs to order more stock, it wants to exchange purchase orders and invoices electronically.

It is possible to connect MCHS Trading's systems directly with all its suppliers. However, because each organization is an independent legal entity, with its own governance rules, all parties are keen to operate a protected gateway where details of all information exchanged are secured and audited.

The gateway is implemented using a specialized Electronic Data Interchange (EDI) INFORMATION BROKER designed for business partners to exchange information. The information broker is named Supplier-net as it is the gateway that is connecting MCHS Trading to its supplier network, as seen in Figure 2.23.

![](img/4013b3e9f3f8563c7d49ac3f7af736a1_86_0.png)

Figure 2.23 Introducing an information broker to control information flows to suppliers.

When Supplier-net is in place, the interaction is much more efficient. The flows are illustrated in Figure 2.24.

![](img/4013b3e9f3f8563c7d49ac3f7af736a1_87_0.png)

Figure 2.24 Using Supplier-net to connect electronically with suppliers.

The numbers on the diagram for Figure 2.24 refer to these notes:

- 1. Supplier-net received new product details from the suppliers.
- 2. The buyer receives new product details from Supplier-net and identifies products to add to the product catalog. The buyer updates the Product Hub application with new product details—these are distributed to the order-processing systems, including Shipping.
- 3. When Shipping detects low stock, it sends supplier orders to the Purchasing application, which generates purchase orders, and updates the Accounts Payable application.
- 4. Purchasing forwards purchase orders both to Accounts Payable and Supplier-net, which sends them to the appropriate suppliers.
